# Research: sources/linux/tools/testing/selftests/bpf/test_tag.c

## Purpose
`test_tag.c` validates that kernel-reported BPF program tags match the SHA-256 hash of the canonical instruction stream. It does this for generated immediate-only programs and map-FD programs across a range of instruction lengths.

## Important APIs/data structures
The global `prog[BPF_MAXINSNS]` buffer is filled by `bpf_gen_imm_prog()` or `bpf_gen_map_prog()`. `bpf_try_load_prog()` loads a generated `BPF_PROG_TYPE_SCHED_CLS` program through `bpf_test_load_program()`. `tag_from_fdinfo()` reads `prog_tag` from `/proc/<pid>/fdinfo/<progfd>`. `tag_from_alg()` computes the local SHA-256 digest through the Linux `AF_ALG` hash interface. `do_test()` compares the first 8 tag bytes for each length.

## Control flow
`main()` enables libbpf strict mode, creates a small hash map, then performs five rounds of two test sweeps: immediate programs from length 2 to `BPF_MAXINSNS`, and map-FD programs from length 3 to `BPF_MAXINSNS`. Each sweep generates, loads, reads the kernel tag, recomputes the hash over the canonicalized instruction buffer, compares, closes the program FD, yields, and increments the test count.

## Dependencies
The file depends on Linux BPF/filter macros, `AF_ALG` SHA-256 support, libbpf BPF syscall wrappers, and local `testing_helpers.h`. It includes kernel filter macros from `../../../include/linux/filter.h`.

## Integration points
It is a standalone BPF selftest executable. It exercises the kernel's program-tag logic through `/proc` fdinfo and the user-space load helper shared with other selftests.

## Risks
The test uses `assert()` heavily, so failures abort instead of producing graceful kselftest diagnostics. It assumes `AF_ALG` hash support is available and that `/proc/<pid>/fdinfo` exposes `prog_tag`. Map-FD programs require re-filling with zero map FDs after load so the local hash matches the kernel's sanitized tag input; changing loader canonicalization can affect this comparison.

## Test/build signals
Success prints `test_tag: OK (<count> tests)` and exits 0. Any mismatch prints fdinfo and AF_ALG tags before exiting 1. Build requires BPF instruction macros and the shared testing helper implementation.
