# Research: sources/linux/tools/testing/selftests/net/lib/xdp_dummy.bpf.c

## Purpose
This is a minimal XDP BPF program used by selftests that need an attachable XDP program without changing packet behavior.

## Important APIs/Data Structures
- `xdp_dummy_prog` is an `SEC("xdp")` entry point returning `XDP_PASS`.
- `xdp_dummy_prog_frags` is an `SEC("xdp.frags")` entry point returning `XDP_PASS`.
- `_license` declares GPL licensing for helper availability.

## Control Flow
Both entry points ignore the packet context and immediately pass packets to the normal stack.

## Dependencies
It depends on Linux BPF headers and libbpf helper section macros.

## Integration Points
Built by `net/lib/Makefile` into a BPF object. Tests can attach it to exercise attach/detach, mode support, or fragmented XDP program paths without packet modification.

## Risks
The program intentionally has no filtering or side effects, so it cannot validate packet processing beyond attachability and pass behavior. Kernel support for `xdp.frags` may vary.

## Test/Build Signals
Build success produces `xdp_dummy.bpf.o`. Runtime success is successful load/attach and unaffected traffic flow.
