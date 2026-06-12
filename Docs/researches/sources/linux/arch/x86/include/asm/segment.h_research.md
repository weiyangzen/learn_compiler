# Research: sources/linux/arch/x86/include/asm/segment.h

## Purpose
Provides a declaration-heavy architecture header for segment selector and GDT/LDT layout. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `early_ignore_irq`, `vdso_encode_cpunode`, `vdso_read_cpunode`, `seg`, `__loadsegment_fs`
- Notable macros/constants: `_ASM_X86_SEGMENT_H`, `GDT_ENTRY`, `GDT_ENTRY_BOOT_CS`, `GDT_ENTRY_BOOT_DS`, `GDT_ENTRY_BOOT_TSS`, `__BOOT_CS`, `__BOOT_DS`, `__BOOT_TSS`, `SEGMENT_RPL_MASK`, `USER_SEGMENT_RPL_MASK`, `USER_RPL`, `SEGMENT_TI_MASK`, ...

## Control Flow
The header exposes entry points such as `early_ignore_irq`, `early_ignore_irq` that other x86 code calls as part of its runtime path. Inline helpers like `vdso_encode_cpunode`, `vdso_read_cpunode`, `seg`, `__loadsegment_fs` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_SEGMENT_H`, `GDT_ENTRY`, `GDT_ENTRY_BOOT_CS`, `GDT_ENTRY_BOOT_DS` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/const.h`, `asm/alternative.h`, `asm/ibt.h`, `asm/cache.h`

## Integration Points
- Acts as the call boundary for implementation units that provide `early_ignore_irq`, `early_ignore_irq`.

## Risks
- This header carries many compile-time knobs, so small macro edits can produce broad behavioral changes without a single obvious call site.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere segment.h is included.
- Link/build signal: providers and callers of `early_ignore_irq`, `early_ignore_irq` must still agree on prototypes and calling convention.
