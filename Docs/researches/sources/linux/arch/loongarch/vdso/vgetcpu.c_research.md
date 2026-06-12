# Research: sources/linux/arch/loongarch/vdso/vgetcpu.c

## Purpose
This file implements the LoongArch vDSO fast-path for `getcpu()`, returning the current CPU and NUMA node without a system call.

## Important APIs/data structures
- `read_cpu_id()`.
- `__vdso_getcpu(unsigned int *cpu, unsigned int *node, void *unused)`.
- `vdso_u_arch_data.pdata[cpu_id].node`.

## Control flow
- `read_cpu_id()` uses `rdtime.d` on 64-bit or `rdtimel.w` on 32-bit to obtain the current CPU identifier from a time/CPU register path.
- `__vdso_getcpu()` reads the CPU ID, stores it through `cpu` if non-NULL, looks up the NUMA node in the vDSO architecture datapage if `node` is non-NULL, and returns 0.

## Dependencies
- `asm/vdso.h` for architecture vDSO shared data structures.
- Inline assembly using LoongArch register semantics.

## Integration points
- Exported as a user-facing vDSO symbol, avoiding a syscall for applications that query CPU and node frequently.
- Depends on the kernel populating `vdso_u_arch_data`.

## Risks
- The meaning of the register read as CPU ID is architecture-specific; if firmware/kernel coordination changes, userspace may observe wrong CPU numbers.
- No bounds check is performed on `cpu_id` before indexing `pdata`.

## Test/build signals
- Runtime signals: `getcpu()` callers should receive consistent CPU/node values matching scheduler placement.
