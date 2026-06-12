# Research: sources/linux/arch/powerpc/kernel/vdso/getcpu.S

## Purpose
This file provides the vDSO implementation of `__kernel_getcpu`, returning the current CPU and NUMA node without a syscall where the architecture can support it.

## Important APIs/Data Structures
- On PPC64, the implementation reads `SPRN_SPRG_VDSO_READ`, where the kernel packs CPU and node IDs.
- On non-SMP non-PPC64 builds, the function returns zeros directly.
- The exported symbol is `__kernel_getcpu`.

## Control Flow
The PPC64 variant reads the packed SPR value, extracts low 16 bits for CPU and the next 16 bits for node, conditionally stores them to caller-provided pointers, and returns success. The non-SMP fallback similarly writes zero if the pointers are non-null.

## Dependencies
- Requires `vdso_getcpu_init()` in `vdso.c` to populate the SPRG field before use on PPC64.
- Build/export decisions are further controlled by the linker scripts.

## Integration Points
- Exposed through the vDSO to libc/runtime `getcpu()` implementations.
- Tied to early boot per-CPU initialization that sets the packed CPU/node value.

## Risks
- The ABI assumes 16-bit packing for both CPU and node IDs; `vdso_getcpu_init()` warns if either exceeds that range.
- Behavior differs by configuration: on some builds the symbol is omitted entirely, and on others it is a constant-zero helper.

## Test/Build Signals
- The linker scripts only export `__kernel_getcpu` under the configurations that support it.
- Runtime correctness depends on CPU hotplug/init paths keeping the packed SPR value accurate.
