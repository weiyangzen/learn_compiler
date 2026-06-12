# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/infra/qdiscs.json

## Purpose

`qdiscs.json` is a broad infrastructure regression suite for qdisc/class interactions. Its 41 cases cover notification behavior, backlog and qlen accounting, nested qdisc enqueue/dequeue corner cases, invalid child attachment, class lifecycle failures, and underflow/use-after-free regressions.

## Important APIs/Data Structures

The file is a JSON array of tc-testing cases using `setup`, `cmdUnderTest`, `verifyCmd`, regex matches, and teardown. It exercises `tc qdisc`, `tc class`, and `tc -s qdisc show` across qdiscs including ingress, clsact, HTB, HFSC, DRR, QFQ, ETS, TBF, SKBPRIO, HHF, CODEL, PIE, FQ, FQ_CODEL, FQ_PIE, CAKE, NETEM, BLACKHOLE, RED, SFB, CBS, and DUALPI2. Some cases use `ping` traffic and some require both `nsPlugin` and `scapyPlugin`.

## Control Flow

Cases build nested qdisc/class topologies in setup, run one mutation or traffic-generating command, then verify counters, class listings, or expected failure. Positive cases check that queue accounting remains sane after forced drops, GSO backlog paths, reentrant enqueue/dequeue, and parent/child combinations. Negative cases attempt invalid child placement, deleting active qdiscs/classes, or provoking underflow conditions and expect nonzero exits while preserving state.

## Dependencies

The suite requires namespace isolation, `$TC`, `$DUMMY`, `$DEV1`, sometimes `$ETH`, traffic generation with `ping`, and many qdisc/class modules. It also depends on tc statistics output and kernel notification/accounting behavior. Scapy is required for cases that synthesize more precise traffic.

## Integration Points

This file is the integration layer for scheduler internals: parent qdiscs, child leaves, class activation, queue length notification, backlog accounting, GSO skb handling, and qdisc lookup rules. It complements per-qdisc JSON files by testing combinations that only fail when multiple schedulers interact.

## Risks

The breadth of qdisc dependencies makes environment coverage fragile. Timing- and traffic-sensitive cases can be noisy if packet generation behaves differently in the namespace. Regexes over `tc -s` output can break with formatting changes. Several tests intentionally expect failures, so setup validity is essential to ensure the intended path is tested.

## Test/Build Signals

Signals include valid JSON, 41 collected qdisc infrastructure tests, exit distribution of 28 successes, eight exit `1` cases, and five exit `2` cases, successful stats/class verification, and no kernel warnings such as qlen underflow, use-after-free, divide-by-zero, or soft lockups.
