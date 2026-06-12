# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/cbs.json

## Purpose

`cbs.json` validates the Credit Based Shaper qdisc. Its ten cases cover default creation, individual and combined credit/slope parameters, replacement, change, deletion, and class output.

## Important APIs/Data Structures

The tested commands are `tc qdisc add|replace|change|del|show` and `tc class show` with root `cbs`. Parameters include `hicredit`, `locredit`, `sendslope`, and `idleslope`. Expected output also includes the implicit child `pfifo` qdisc and `offload 0`.

## Control Flow

Creation cases add root CBS on `$DUMMY` with default or explicit parameters, then verify `qdisc cbs 1: root` output. Mutation cases install baseline CBS state and use `replace` or `change` to confirm the new slope values. The delete case removes the qdisc by handle. The class case verifies that CBS exposes class output under `tc class show`.

## Dependencies

The cases require `nsPlugin`, `$TC`, `$DUMMY`, and kernel/iproute2 CBS support. They depend on tc output for CBS numeric fields and the default `pfifo` child display.

## Integration Points

The file connects CBS netlink option parsing with qdisc lifecycle operations and classful qdisc reporting. It also checks that the default child queue appears in qdisc show output.

## Risks

CBS is often tied to TSN/offload contexts, but these tests expect software behavior with `offload 0`. Output order and default child qdisc formatting are potential drift points. All cases expect success, so missing CBS support is immediately visible.

## Test/Build Signals

Signals include valid JSON, ten collected CBS tests, all expecting exit `0`, exact credit/slope values in `tc qdisc show`, visible `pfifo` child output, and `class cbs` output.
