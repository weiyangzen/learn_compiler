# Research: sources/linux/arch/s390/kernel/bpf.c

## Purpose
This file exposes a minimal s390-specific BPF kfunc that lets BPF programs retrieve the current CPU’s lowcore pointer.

## Important APIs/data structures
The single API is `__bpf_kfunc struct lowcore *bpf_get_lowcore(void)`, bracketed by `__bpf_kfunc_start_defs()` and `__bpf_kfunc_end_defs()`.

## Control flow
At runtime, a BPF program calls `bpf_get_lowcore()`, which directly returns `get_lowcore()`. There is no extra validation or transformation in this file.

## Dependencies
It depends on `asm/lowcore.h` and `<linux/btf.h>`, which provide the lowcore accessor and the BPF/BTF kfunc definition machinery.

## Integration points
This is an integration bridge between s390 per-CPU lowcore state and BPF programs that are allowed to call arch-specific kfuncs.

## Risks
The surface is intentionally small, but it exposes a low-level per-CPU structure to BPF-side consumers. Safety therefore depends on the broader BPF verifier and kfunc permission model, not on this file.

## Test/build signals
There are no local tests. Build signals are successful BTF/kfunc registration and inclusion under `CONFIG_BPF_SYSCALL`. Runtime validation depends on BPF programs being able to resolve and call the kfunc safely.
