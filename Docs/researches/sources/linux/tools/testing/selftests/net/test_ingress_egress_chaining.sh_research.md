# Research: sources/linux/tools/testing/selftests/net/test_ingress_egress_chaining.sh

## Purpose
This shell selftest verifies tc mirred chaining between ingress and egress paths. It sets up two veth pairs and redirects ingress traffic between them, then adds an egress-to-ingress redirect to bypass a veth pipe and confirms TCP traffic still succeeds.

## Important APIs/Data Structures
- Randomized names `ns`, `veth1`, `veth2`, `peer1`, and `peer2` avoid collisions.
- `needed_mods` lists `act_mirred`, `cls_flower`, and `sch_ingress`.
- `config()` creates the topology and tc filters.
- `test_run()` runs `udpgso_bench_rx` and `udpgso_bench_tx` in TCP mode.
- `cleanup()` removes background receivers, links, and namespace.

## Control Flow
The script checks root privileges and module availability, registers cleanup, creates two veth pairs with one peer in a namespace, configures ingress qdiscs on both veths to redirect traffic to the opposite veth egress, then attaches a clsact egress filter on `peer1` that redirects ingress to `veth1`. It starts the receiver, sends TCP benchmark traffic from the namespace to `peer1`, and reports success if the sender completes.

## Dependencies
Runtime dependencies include root, `modinfo`, tc modules `act_mirred`, `cls_flower`, `sch_ingress`, `iproute2`, network namespaces, veth, `tc`, and compiled `udpgso_bench_rx` and `udpgso_bench_tx` binaries in the current directory.

## Integration Points
This test targets tc action chaining and mirred redirect interactions in the net selftest suite. It uses benchmark helper binaries only as traffic generators and receivers.

## Risks
The module skip message always says `Need act_mirred module` even when a different module is missing. `killall -q -9 udpgso_bench_rx` may affect unrelated same-named processes in the namespace or host context. Random interface names reduce but do not eliminate collision risk.

## Test/Build Signals
There is no script compile step, but helper binaries must exist. Passing output includes `traffic failed` not appearing and `Test passed`; skip exits with code 4 for missing root or modules.
