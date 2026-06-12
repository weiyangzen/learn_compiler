# Research: sources/linux/tools/testing/selftests/bpf/xsk_xdp_common.h

## Purpose
This header provides small constants and a packet-count structure shared by XSK/XDP tests.

## Important APIs/data structures
- `MAX_SOCKETS` sets the expected number of sockets in simple tests.
- `PKT_HDR_ALIGN` defines an Ethernet-header-plus-padding alignment offset.
- `struct xdp_info` contains a 64-bit packet count aligned to 32 bytes for companion XDP logic.

## Control flow
There is no executable control flow. C and BPF sources include the header to agree on constants and metadata layout.

## Dependencies
It depends on Ethernet header definitions being visible to consumers that use `PKT_HDR_ALIGN`.

## Integration points
It is a shared ABI fragment for XSK/XDP tests, especially code that needs matching packet alignment and a cacheline-conscious packet counter between userspace and BPF.

## Risks
- Layout or constant changes must be synchronized across all C and BPF users.
- The header is intentionally small, so its meaning is dependent on including test code.

## Test/build signals
Build signal is successful inclusion by XSK/XDP test programs. Runtime signal is correct packet alignment and socket selection in the associated tests.
