# Research: sources/linux/tools/testing/selftests/bpf/progs/xdp_dummy.c

## Purpose
This is a minimal XDP program used as a simple load/attach fixture. It accepts every packet without inspecting data.

## Important APIs/Data Structures
The file defines `KBUILD_MODNAME`, includes BPF helper definitions, and exposes `xdp_dummy_prog(struct xdp_md *ctx)` in `SEC("xdp")`.

## Control Flow
The entry point immediately returns `XDP_PASS`. There are no maps, helper calls, packet reads, or mutable globals.

## Dependencies
It depends on `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, the XDP program type, and GPL licensing for helper availability.

## Integration Points
Selftests can use it as a lightweight XDP object for attach, replace, or smoke-test flows where packet behavior is intentionally neutral.

## Risks
Risk is minimal. Any failure is likely environmental, such as inability to compile BPF or attach XDP, not logic in the program.

## Test/Build Signals
Build should produce a single XDP program and license section. Runtime behavior is always `XDP_PASS`.
