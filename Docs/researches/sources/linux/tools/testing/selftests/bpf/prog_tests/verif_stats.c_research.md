# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/verif_stats.c

## Purpose
Checks that verifier statistics are exposed through `bpf_prog_info` by loading a simple trace vprintk program and asserting `verified_insns` is nonzero.

## Important APIs/Data Structures
Uses `trace_vprintk_lskel`, `struct bpf_prog_info`, `bpf_prog_get_info_by_fd`, and the light-skeleton program FD `skel->progs.sys_enter.prog_fd`.

## Control Flow
`test_verif_stats()` opens and loads the light skeleton, queries program info for the `sys_enter` program, asserts the query succeeds, then checks that the verifier reported at least one verified instruction.

## Dependencies
Depends on `test_progs.h` and `trace_vprintk.lskel.h`.

## Integration Points
Connects the BPF object load path with kernel program-info introspection, specifically the verifier accounting field used by bpftool and diagnostics.

## Risks
The test assumes the skeleton program loads successfully and the kernel supports filling `verified_insns`. Any loader or kernel API regression can look like a statistics failure.

## Test/Build Signals
Passing signals are a valid loaded skeleton, successful `bpf_prog_get_info_by_fd`, and `info.verified_insns > 0`.
