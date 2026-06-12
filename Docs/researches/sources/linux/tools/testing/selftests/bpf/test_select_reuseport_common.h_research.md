# Research: sources/linux/tools/testing/selftests/bpf/test_select_reuseport_common.h

## Purpose
This header defines shared data contracts for BPF select-reuseport selftests. It provides status result identifiers and simple command/data-check structures exchanged between user-space tests and BPF programs.

## Important APIs/data structures
`enum result` enumerates expected pass/drop outcomes and error classes: inner-map failure, skb data failure, `sk_select_reuseport` failure, miscellaneous drop, pass, pass-with-select error, and `NR_RESULTS`. `struct cmd` carries a reuseport target index and a `pass_on_failure` switch. `struct data_check` captures packet metadata expected by the BPF program: IP protocol, source/destination addresses, ports, Ethernet protocol, `bind_inany`, packet length, and hash.

## Control flow
The header has no executable control flow. Tests populate `cmd` and `data_check` values, then BPF/user-space code compares observed packet selection behavior against the enum result counters.

## Dependencies
It includes `<linux/types.h>` for fixed-width kernel types such as `__u32`, `__u16`, and `__u8`.

## Integration points
Both user-space select-reuseport tests and BPF programs can include this file to agree on map value layout and result indexing. The zero-length `equal_check_end` marker in `struct data_check` gives code a boundary for equality checks over the leading fields before length/hash.

## Risks
Any layout change breaks ABI compatibility with compiled BPF objects and map values. The zero-length array is a GNU extension and must remain positioned before fields intentionally excluded from some equality checks. Enum order matters if counters are stored by numeric index.

## Test/build signals
Build success indicates shared struct definitions are visible to all select-reuseport components. Runtime signal comes from matching expected enum counters and packet metadata comparisons in the associated selftests.
