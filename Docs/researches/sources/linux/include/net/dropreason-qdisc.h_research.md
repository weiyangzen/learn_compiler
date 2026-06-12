# Research: sources/linux/include/net/dropreason-qdisc.h

## Purpose
`dropreason-qdisc.h` defines traffic-control qdisc-specific extended drop reasons.

## Important APIs/data structures
It provides the `DEFINE_QDISC_DROP_REASON` macro list and `enum qdisc_drop_reason`, including qdisc subsystem base value, generic drop, overlimit, congestion, flow table exhaustion, flood protection, band/horizon/flow limits, L4S non-ECN step drops, and max sentinel.

## Control flow
Qdisc code reports a qdisc-specific reason in addition to the core `SKB_DROP_REASON_QDISC_DROP` context. The enum values are offset by the qdisc subsystem tag using `SKB_DROP_REASON_SUBSYS_QDISC` and `SKB_DROP_REASON_SUBSYS_SHIFT`.

## Dependencies
It depends on `net/dropreason.h` for subsystem identifiers and core drop reason bit layout.

## Integration points
The header integrates TC qdisc algorithms with drop tracing, especially queue limit, congestion-control, fairness, and L4S diagnostics.

## Risks
The enum must remain aligned with subsystem registration and reason string generation. A zero value is intentionally invalid/unspecified, so qdisc code should not report it as a real drop reason.

## Test/build signals
Build signals come from qdisc drop tracepoint users. Runtime tests should verify qdisc drops emit specific qdisc reasons for overlimit, congestion, flow limit, and L4S non-ECN cases.
