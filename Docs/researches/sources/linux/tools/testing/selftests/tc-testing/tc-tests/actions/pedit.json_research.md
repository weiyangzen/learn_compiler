# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/actions/pedit.json

## Purpose

This file defines 69 tc-testing cases for the `pedit` traffic-control action. It is a broad parser and output-normalization suite for packet editing keys, covering raw offset edits, layered Ethernet/IP/IPv6/TCP/UDP field edits, mixed raw and layered operations, controls, invalid values, and preservation of existing state after invalid replacement.

## Important APIs/Data Structures

The file is a JSON array of tc-testing case objects. The tested CLI surface is `tc actions add/replace action pedit`, especially:

- raw operations: `munge offset <n> u8|u16|u32 set|add|clear|invert|preserve [retain mask] [at offmask shift]`
- layered operations: `munge eth src|dst|type`, `ip src|dst|ihl|dsfield|ttl|protocol|ce|df|mf|firstfrag|nofrag|tos|precedence|dport|sport|icmp_type|icmp_code`
- IPv6 operations: `ip6 src|dst|traffic_class|flow_lbl|payload_len|nexthdr|hoplimit`
- transport operations: `tcp dport|sport|flags` and `udp dport|sport`
- extended mode via `pedit ex`
- controls such as `pass`, `pipe`, `continue`, `jump`, and `reclassify`

The important state exposed in verification output is the pedit action control, number of keys, each key index, computed layer-relative or raw offset, value, mask, and operation type such as `val` or `add`.

## Control Flow

Each case flushes pedit actions before running the command under test. Positive tests create pedit actions and then verify the computed key representation in `tc actions list`. Several verification commands pipe through `grep 'key '` to focus on key lines.

The raw-offset group validates alignment and packing for u32, u16, u8, multi-key sequences, offset overflow, negative offsets, retain masks, clear/invert/preserve behavior, and dynamic `at/offmask/shift` addressing. The Ethernet group checks source, destination, type, invalid MAC strings, invalid EtherType overflow, add/invert operations, and repeated type edits.

The IPv4 group validates source and destination addresses, header fields, TTL/protocol packing, duplicate edits, flag/fragment fields, ToS and precedence with controls, beyond-IP fields such as ports and ICMP type/code, and rejection of invalid TTL or extended beyond-IP syntax. The IPv6 group validates 128-bit address expansion into four keys, rejects unsupported retain usage, and covers traffic class, flow label, payload length, next header, and hop limit. TCP/UDP cases validate port and flag edits, including invalid negative port values. The final mixed cases combine many operation types in one command to exercise parser sequencing.

## Dependencies

All cases require `nsPlugin` and the `$TC` harness variable. No interface or traffic setup is declared in the file; this is a standalone action parser/state suite.

The tests require pedit support for both classic and extended layered syntax. They also rely on the tc output format that prints key locations such as `ipv4+8`, `ipv6+0`, `eth+4`, `tcp+0`, and raw offsets.

## Integration Points

The categories are `actions` and `pedit`. The file integrates with the tc-testing runner by declaring parser inputs and expected serialized action state. It indirectly tests iproute2's conversion from human field names into kernel pedit keys and masks.

Because many regexes assert exact computed values and masks, this file is also an integration point between CLI parsing, endian/packing logic, and kernel action dump formatting. The invalid `goto chain` replace case verifies that failed control parsing does not overwrite an existing action at the same index.

## Risks

This is one of the most formatting-sensitive action suites. Small changes to spacing, layer prefixes, key numbering, mask spelling, action-control wording, or output ordering can break many patterns.

The raw-offset cases encode subtle alignment and mask behavior. Regressions may be hard to diagnose from a single failed regex because multiple logical edits can be packed into the same 32-bit key. The mixed-operation cases are especially sensitive to parser ordering.

Some negative tests verify failure by running `/bin/true` with an empty or whitespace match pattern, so the real signal is the expected exit code of `cmdUnderTest`. A harness change that overemphasizes verify output could obscure these parser-failure tests.

## Test/Build Signals

The file contains 58 success-path tests and 11 expected-failure tests. Passing signals include exact key count, offset, value, mask, control, and layer-prefix output for valid pedit actions, plus exit code `255` for invalid alignment, overflow, malformed MAC/address/field values, unsupported option combinations, and invalid replacement control.
