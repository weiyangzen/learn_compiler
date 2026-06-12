# Research: sources/linux/tools/testing/selftests/drivers/net/ocelot/tc_flower_chains.sh

## Purpose
This Ocelot test validates TC flower chain mapping to the Ocelot VCAP pipeline. It checks VLAN pop/push/modify and skb priority editing across ingress and egress hardware offload chains.

## Important APIs/data structures
Helpers `IS1`, `IS2`, and `ES0` map Ocelot VCAP lookup/policy positions to chain numbers. `create_tcam_skeleton` installs required `goto` rules between chain stages. Tests use VLAN interfaces `h1.100` and `h1.200`, bridge `br0`, and per-priority ethtool counter `rx_green_prio_7`.

## Control flow
Setup brings up four interfaces, creates the TCAM skeleton on `swp1`, bridges switch ports, creates VLAN uppers, and installs representative flower rules. Test cases send packets with `mausezahn` and observe tcpdump captures or hardware counters for VLAN pop, push, ingress modify, egress modify, and priority edit.

## Dependencies
It requires `tcpdump`, `mausezahn` through forwarding libs, `tc`, bridge/VLAN support, ethtool stats, and Ocelot TC flower offload. It sources `tc_common.sh` and `lib.sh`.

## Integration points
The file explicitly documents and uses Ocelot's fixed VCAP IS1/IS2/ES0 chain model, validating kernel driver chain offload rules through ordinary `tc` commands.

## Risks
Missing `goto` actions or chain setup breaks later rule offload. Tcpdump matching depends on packet formatting, and one VLAN-pop case works around a known Mausezahn VLAN builder issue by sending through an 802.1Q upper.

## Test/build signals
Five test cases run via `tests_run`; packet capture greps and counter deltas set `RET` before `log_test`.
