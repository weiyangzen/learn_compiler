# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/bpf_gotox.c

## Purpose

`bpf_gotox.c` tests BPF jump-table and `goto`-style control-flow lowering, including `BPF_MAP_TYPE_INSN_ARRAY` relocation behavior and verifier restrictions around `ldimm64` offsets.

## Important APIs and Data Structures

The file uses `bpf_gotox.skel.h`, `bpf_prog_test_run_opts()`, `bpf_obj_get_info_by_fd()`, `bpf_map_get_fd_by_id()`, `bpf_map_create()`, `bpf_map_freeze()`, `bpf_prog_load()`, and raw `struct bpf_insn` arrays. Helper groups include simple output checkers, map-count validation for jump tables, and low-level loaders for `BPF_MAP_TYPE_INSN_ARRAY`.

## Control flow

`test_bpf_gotox()` opens and loads the skeleton, skips globally if the BPF object reports unsupported conditions, and runs subtests for switch shapes, big jump tables, static/nonstatic globals, alternate sections, one jump with two maps, one map with two jumps, and `ldimm64` offset validation. Low-level subtests create and freeze instruction-array maps, load raw programs, and either run them or assert verifier rejection.

## Dependencies

The file depends on generated skeletons, Linux BPF instruction macros, libbpf program/map APIs, raw tracepoint program loading, and kernel support for instruction-array maps and goto/jump-table relocation.

## Integration points

This test integrates compiler-emitted jump-table patterns with libbpf relocation and kernel verifier/JIT handling. It also checks that duplicate jump table references can share one instruction-array map where expected.

## Risks

Expected verifier errno values such as `-EACCES` are strict. Raw instruction arrays are easy to make architecture or verifier-policy sensitive. Section-offset and global-data variants must stay synchronized with the paired BPF source and generated skeleton.

## Test and Build Signals

Passing signals include correct return values for each switch input, exactly one instruction-array map in the shared-map case, accepted valid raw programs, rejected invalid offsets, and successful LLVM-generated goto-offset checks.
