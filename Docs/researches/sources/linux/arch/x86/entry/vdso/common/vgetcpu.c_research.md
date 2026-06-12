# Research: sources/linux/arch/x86/entry/vdso/common/vgetcpu.c

## Purpose
Implements the x86 vDSO fast path for `getcpu()`, allowing user space to read the current CPU and NUMA node without a syscall.

## Important APIs/Data Structures
Exports `__vdso_getcpu` and a weak public alias `getcpu`. The only real helper call is `vdso_read_cpunode(cpu, node)`, which reads the shared vDSO/vvar CPU-node data.

## Control Flow
The function reads the current CPU and node into the supplied pointers and always returns `0`. There is no fallback logic in this wrapper.

## Dependencies
Depends on `vdso/processor.h` for `vdso_read_cpunode()` and on the shared vvar data arrangement established by the x86 vDSO mapping code. ABI-specific wrappers in `vdso32/` and `vdso64/` include this same source textually.

## Integration Points
This is the common implementation used by both 32-bit and 64-bit x86 vDSOs. Its exported symbol is listed in the ABI-specific linker scripts and relies on `vma.c` placing the expected vvar data pages.

## Risks
The wrapper is simple; the main risk is ABI mismatch or stale assumptions about the shared-data layout. If `vdso_read_cpunode()`’s contract changes, this file would silently expose wrong CPU/node information to userland.

## Test/Build Signals
Build signals are successful inclusion into each vDSO image and export of `__vdso_getcpu`. Runtime signals are `getcpu()` returning stable CPU/node data without entering the kernel, especially on NUMA and CPU-migration heavy workloads.
