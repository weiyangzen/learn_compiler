# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/bpf_insn_array.c

## Purpose

`bpf_insn_array.c` tests `BPF_MAP_TYPE_INSN_ARRAY` behavior. It validates translation from original instruction offsets to JIT/transformed offsets, restrictions on invalid indexes, required map freezing, no map reuse across programs, JIT blinding behavior, and rejection of BPF-side lookup operations.

## Important APIs and Data Structures

The file constructs raw `struct bpf_insn` programs and `struct bpf_insn_array_value` entries. Helpers include `map_create()`, `prog_load()`, `__check_success()`, mapping-shape tests, invalid-index tests, `set_bpf_jit_harden()`, `check_blindness()`, `check_load_unfrozen_map()`, `check_no_map_reuse()`, and `check_bpf_no_lookup()`.

## Control flow

On supported builds, `test_bpf_insn_array()` runs subtests through `__test_bpf_insn_array()`. Success-path helpers create an instruction-array map, populate original offsets, freeze it, load a program with the map fd in `fd_array`, then read back translated offsets. Negative tests construct bad map entries or usage patterns and assert expected load failures such as `-EINVAL` or `-EBUSY`.

## Dependencies

The file depends on Linux BPF instruction macros, libbpf low-level load/map APIs, `/proc/sys/net/core/bpf_jit_harden` write access for the blinding subtest, and conditional kernel support for instruction-array maps. Unsupported builds skip the full suite.

## Integration points

This test directly exercises the kernel verifier and loader support for instruction-array maps, which are also used by compiler-generated jump-table support. It complements `bpf_gotox.c` with lower-level map behavior checks.

## Risks

The blinding test mutates a system sysctl and must restore it. Some environments may not permit writing `bpf_jit_harden`, causing that subpath to skip cleanup early. Raw instruction offsets are fragile; verifier policy changes can require expected errno updates.

## Test and Build Signals

Passing signals are correct translated offsets for mapping tests, successful restoration of JIT hardening level, expected verifier rejections for invalid/unfrozen/reused maps, and successful normal map lookup program loading in the control case.
