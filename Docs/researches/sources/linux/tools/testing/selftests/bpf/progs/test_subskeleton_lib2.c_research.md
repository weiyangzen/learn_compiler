# Research: sources/linux/tools/testing/selftests/bpf/progs/test_subskeleton_lib2.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_subskeleton_lib2.c` is a secondary library object for subskeleton tests, exporting small globals or functions consumed by a linked main object. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- maps `map2` (BPF_MAP_TYPE_HASH).
- globals `var6`, `LICENSE`.

## Control Flow
No executable `SEC()` BPF entry point appears in this file; it is consumed as a header, static-link object, or verifier fixture rather than as a standalone attach target. Control intentionally crosses BPF subprogram and object-linking boundaries so the verifier, linker, and skeleton generation paths observe the call graph and symbol visibility.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `bpf/bpf_helpers.h`.

## Integration Points
user-space selftests can prepopulate, read, or pin the declared maps to drive assertions; global variables provide a skeleton-visible result channel for assertions.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build signal is successful BPF object compilation or linking into a companion object; runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
