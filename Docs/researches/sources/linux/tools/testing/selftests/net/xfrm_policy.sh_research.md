# Research: sources/linux/tools/testing/selftests/net/xfrm_policy.sh

## Purpose
`xfrm_policy.sh` tests XFRM policy lookup, policy-tree overlap handling, exceptions, hash-threshold changes, and random insertion order. It verifies that ESP tunnel policies are matched for expected traffic and bypassed for explicit exceptions.

## Important APIs/Data Structures
The script defines ESP keys/SPIs, namespace array `ns[]`, and helpers `do_esp_policy`, `do_esp`, `do_overlap`, `do_esp_policy_get_check`, `do_exception`, `do_dummies4`, `do_dummies6`, `check_ipt_policy_count`, `check_xfrm`, `check_exceptions`, `check_hthresh_repeat`, and `check_random_order`. It uses iptables policy match counters as an oracle for whether forwarded ICMP matched IPsec.

## Control Flow
After root/tool checks, it creates four namespaces in a chain, configures IPv4/IPv6 addresses/routes, enables forwarding, and installs iptables policy counter rules. It installs ESP states and policies between the middle routers, adds dummy policies, verifies policy get operations, confirms baseline `.254` traffic uses IPsec, adds exception/direct policies, then repeatedly validates expected IPsec/bypass behavior through overlap additions, hthresh changes, policy flush/rebuild, repeated hthresh updates, and randomized policy insertion.

## Dependencies
Requires root privileges, `ip`, `iptables`, namespaces, veth, XFRM/IPsec, ESP algorithms (`aes`, `sha1`), and `lib.sh`.

## Integration Points
This is a kernel XFRM policy selftest. It uses `lib.sh` only for namespace setup/cleanup and kselftest skip code, and otherwise directly drives `ip xfrm` and iptables.

## Risks
The test relies on iptables policy match support and counter reset semantics. Randomized policy/address insertion can make failures less reproducible. Large dummy policy sets can be slow. Textual pass/fail output is custom and `ret` accumulates failures.

## Test/Build Signals
Pass messages include `PASS: policy before exception matches`, exception checks, hthresh repeat, and random order. Failures print `FAIL:` lines and exit nonzero. Missing `ip` or `iptables` produces skip output.
