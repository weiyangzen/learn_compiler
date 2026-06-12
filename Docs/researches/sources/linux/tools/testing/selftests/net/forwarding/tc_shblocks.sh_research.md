# Research: sources/linux/tools/testing/selftests/net/forwarding/tc_shblocks.sh

## Purpose
This selftest validates tc shared blocks attached to multiple interfaces. It checks that one block filter observes traffic from both ports and that `indev` can distinguish ports within the shared block.

## Important APIs/Data Structures
`ALL_TESTS` contains `shared_block_test` and `match_indev_test`. The switch ports use clsact with `ingress_block 22` and `egress_block 23`. Filters are installed on block 22, and counters are checked by handle.

## Control Flow
Setup initializes two host/switch pairs and attaches both switch ingress hooks to shared block 22. `shared_block_test` installs a block-level flower rule and sends packets from both hosts, expecting the same rule counter to advance. `match_indev_test` installs two block filters keyed by `indev` and verifies per-port hits. Offload-capable systems rerun with `skip_sw`.

## Dependencies
It sources `tc_common.sh` and `lib.sh`, and requires shared tc block support, flower `indev`, mausezahn, and counter helpers.

## Integration Points
The file tests the relationship between per-interface qdiscs and shared classifier blocks. It also verifies that interface metadata remains available inside a shared block classifier.

## Risks
Shared block behavior may vary in offloaded drivers. Matching by `indev` in a shared block depends on correct metadata attribution. Both host networks use the same IP values, so packet identity relies on interface/MAC separation.

## Test/Build Signals
Signals are block counter checks and `log_test` output, with optional offload rerun. No build step exists.
