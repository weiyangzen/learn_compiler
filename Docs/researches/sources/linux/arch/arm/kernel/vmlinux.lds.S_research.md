# Research: sources/linux/arch/arm/kernel/vmlinux.lds.S

## Purpose
- Defines the final ARM kernel link layout, section ordering, and symbol boundaries that early boot, unwind, percpu, init, and memory-management code rely on.

## Important APIs/Data Structures
- Important layout symbols and macros include stext.
- Section composition changes under configuration guards such as CONFIG_XIP_KERNEL, CONFIG_SMP_ON_UP, CONFIG_ARM_UNWIND, CONFIG_STRICT_KERNEL_RWX, CONFIG_ARM_MPU, CONFIG_DEBUG_ALIGN_RODATA, CONFIG_SMP, CONFIG_HAVE_TCM, CONFIG_COMPILE_TEST.

## Control Flow
- The linker script orders executable, read-only, init, per-CPU, BSS, and discardable sections, then emits assertions that fail the build when alignment or placement invariants are violated.

## Dependencies
- Depends on architecture linker helper macros from vmlinux-xip.lds.S, linux/pgtable.h, asm/vmlinux.lds.h, asm/cache.h, asm/thread_info.h, asm/page.h, asm/mpu.h.

## Integration Points
- Feeds symbol ranges to startup assembly, unwind table discovery, decompression/XIP handling, and permission-setting code that expects exact section boundaries.

## Risks
- Any section-ordering mistake can break early boot, unwind lookup, memory permissions, XIP placement, or per-CPU addressing in ways that are hard to diagnose at runtime.

## Test/Build Signals
- Strong build signals are `ENTRY(stext)`, linker `ASSERT` statements, and the presence of configuration-guarded output sections for unwind, SMP, TCM, XIP, and init data.
