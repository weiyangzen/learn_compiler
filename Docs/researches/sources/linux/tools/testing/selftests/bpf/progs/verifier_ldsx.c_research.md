# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_ldsx.c

## Purpose
This file tests sign-extending load instructions (`LDSX`) across stack/scalar cases, context access rejection, and arena memory. It also includes fallback behavior when CPU v4 support is unavailable.

## Important APIs/Data Structures
It defines an arena map with `BPF_MAP_TYPE_ARENA` and `BPF_F_MMAPABLE`, includes `bpf_arena_common.h`, and uses `bpf_arena_alloc_pages`. Naked programs exercise signed 8-, 16-, and 32-bit loads and assert resulting scalar ranges.

## Control Flow
Early socket tests perform sign-extending loads and return negative values or log-inferred ranges. Context tests attempt signed loads from packet context fields such as XDP and tcx data pointers and expect invalid ctx access. Syscall arena tests allocate/use arena memory and verify sign extension, disassembly, and exception behavior.

## Dependencies
The source depends on CPU v4 LDSX instruction support, arena map support, context access metadata, and verifier scalar range logging. It uses BPF UAPI headers, libbpf helpers, and selftest arena helpers.

## Integration Points
The harness validates return values, verifier log range messages, and rejection strings. The arena cases integrate LDSX instruction support with arena pointer validation and exception handling.

## Risks
Instruction availability varies by toolchain/JIT, so the dummy fallback matters. Arena support and context field rules are evolving areas that can change acceptance or diagnostics.

## Test/Build Signals
Supported runs should show successful sign-extension return values, correct logged scalar ranges, rejected LDSX ctx access, and successful arena LDSX cases. Unsupported CPU v4 environments use the dummy success program.
