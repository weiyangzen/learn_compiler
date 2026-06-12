# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/cake.json

## Purpose

`cake.json` validates the single-queue CAKE qdisc parser, display output, mutation commands, deletion, and class listing. Its 21 cases cover default CAKE behavior and many option combinations.

## Important APIs/Data Structures

The file uses tc-testing case objects around `tc qdisc add|replace|change|del|show` and `tc class show`. Tested CAKE options include `bandwidth`, `autorate-ingress`, `rtt`, `besteffort`, `diffserv8`, `diffserv4`, `flowblind`, `dsthost`, `nat`, `hosts`, `wash`, `no-split-gso`, `dual-srchost`, `ack-filter`, `dual-dsthost`, `ack-filter-aggressive`, `memlimit`, `ptm`, `fwmark`, `atm`, `overhead`, `mpu`, `conservative`, and `ingress`.

## Control Flow

Most cases add a root CAKE qdisc on `$DUMMY`, run `tc qdisc show`, and match the normalized output. Mutation cases install a baseline qdisc and then run `replace` or `change` to verify updated `mpu`/overhead output. The delete case starts with a configured CAKE qdisc and removes it by handle. The class case verifies that CAKE exposes a class listing.

## Dependencies

The cases require `nsPlugin`, `$TC`, `$DUMMY`, and kernel/iproute2 CAKE support. Regexes depend on stable tc output for CAKE defaults such as `bandwidth unlimited`, `diffserv3`, `triple-isolate`, `nonat`, `nowash`, `no-ack-filter`, `split-gso`, `rtt 100ms`, and overhead mode text.

## Integration Points

The file connects CAKE netlink option parsing with qdisc replacement, change handling, show serialization, and class dumping. It is the base single-queue counterpart to `cake_mq.json`.

## Risks

CAKE output formatting is dense and option order matters in the regexes. Defaults can differ if iproute2 or kernel CAKE behavior changes. All cases expect exit `0`, so a missing CAKE module or unsupported option produces immediate suite failures.

## Test/Build Signals

Signals include valid JSON, 21 collected CAKE tests, all expecting exit `0`, matching `tc qdisc show` output for each option combination, successful `replace`/`change`, and a `class cake` entry from `tc class show`.
