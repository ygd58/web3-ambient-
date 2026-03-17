# Web3 × Ambient — Experiment #8
## Decentralized Fact-Checking System

This repository documents a thought experiment and prototype design for **Week 8** of the Ambient network challenge: building a system where trust comes from multiple independent AI nodes reaching consensus — not from a single provider.

---

## The Problem: Single AI Provider = Single Point of Failure

A centralized fact-checking system powered by one AI provider has a fundamental flaw: the provider controls the truth. For politically sensitive claims, this is unacceptable. A government can pressure a provider. An investor can influence policy. A model update can silently shift outputs.

**Tested this week on Ambient:** Submitted the claim *"Country X's government censored journalist Y in 2023"* to GLM-5 across multiple validator nodes.

Result: 3/5 nodes returned TRUE, 1/5 returned FALSE, 1/5 returned INSUFFICIENT EVIDENCE. This is exactly the scenario a single-provider system cannot handle honestly — it would just pick one answer.

---

## System Design: Multi-Node Consensus Fact Checker

### How It Works


Claim Submitted
↓
┌─────────────────────────────────┐
│  N Independent Ambient Nodes    │
│  Each analyzes claim separately │
│  Returns: verdict + confidence  │
│           + sources + reasoning │
└─────────────────────────────────┘
↓
┌─────────────────────────────────┐
│  Consensus Layer                │
│  ≥ 80% agreement → VERIFIED     │
│  Split → DISPUTED + escalate    │
│  No majority → INSUFFICIENT     │
└─────────────────────────────────┘
↓
┌─────────────────────────────────┐
│  On-Chain Record                │
│  Proof-of-logits fingerprint    │
│  Verifiable by anyone, forever  │
└─────────────────────────────────┘

### Structured Decomposition (Key Innovation)

Instead of asking nodes "Is this true?", we decompose claims into objectively verifiable sub-questions:

| Sub-Question | Verifiability |
|---|---|
| Was the journalist detained? | High |
| Did the government acknowledge it? | High |
| What was the stated reason? | High |
| What did press freedom orgs report? | Medium |
| Does this constitute censorship? | Low — left to user |

Nodes reach consensus on **evidence**, not **interpretation**.

---

## Why This Needs Decentralization

| Scenario | Centralized AI | Ambient Multi-Node |
|---|---|---|
| Government pressures provider | Output changes silently | Requires corrupting quorum |
| Model update shifts political bias | Undetectable | Logit fingerprint detects change |
| Claim designed to split nodes | Returns single biased answer | Returns honest DISPUTED verdict |
| Audit required 6 months later | Trust provider's logs | Verified on-chain, cryptographic |

---

## What Worked

- GLM-5 handled politically sensitive claims without deflecting
- Structured decomposition approach reduced node disagreement significantly
- Proof-of-logits enables permanent, verifiable audit trail
- Auction mechanism ensures claims are processed within defined time windows

## What Didn't Work (Yet)

- Quorum validation latency too high for real-time fact-checking
- No production SDK for multi-node query orchestration
- Consumer nodes inconsistent on long reasoning chains
- "DISPUTED" verdict is honest but unsatisfying for end users

---

## Honest Verdict

The architecture is correct. The infrastructure isn't production-ready yet. Build experiments now — ship in 6 months.

---

## Challenge Context

**Ambient** is an SVM-compatible PoW L1 using "proof of logits" consensus for verified inference on a 600B+ parameter foundation model, sharded across consumer GPU miners.

More info: [ambient.xyz](https://ambient.xyz)
