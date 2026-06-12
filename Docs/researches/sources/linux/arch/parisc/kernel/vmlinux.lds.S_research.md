# Research: sources/linux/arch/parisc/kernel/vmlinux.lds.S

## Purpose
Defines the overall PARISC kernel link layout, including init/text/data/BSS ordering, 64-bit descriptor sections, and preservation of `.PARISC.unwind`.

## Important APIs/Data Structures
- Assembly-visible labels: `parisc_kernel_start`, `.exit.data`.
- Notable macros/constants: `BSS_FIRST_SECTIONS`, `CC_USING_PATCHABLE_FUNCTION_ENTRY`, `RO_EXCEPTION_TABLE_ALIGN`, `EXIT_TEXT_SECTIONS`, `MLONGCALL_KEEP`, `MLONGCALL_DISCARD`.
- Important build directives: `OUTPUT_ARCH(hppa)`; `OUTPUT_ARCH(hppa:hppa2.0w)`; `ENTRY(parisc_kernel_start)`; `jiffies = jiffies_64 + 4;`; `jiffies = jiffies_64;`; `SECTIONS`; `. = KERNEL_BINARY_TEXT_START;`; `__init_begin = .;`.

## Control Flow
There is no runtime control flow here; the linker evaluates the script to place input sections, define linker-visible symbols, and discard or export the right subsets of the image.

## Dependencies
- Direct header dependencies include `<asm-generic/vmlinux.lds.h>`, `<asm/cache.h>`, `<asm/page.h>`, `<asm/asm-offsets.h>`, `<asm/thread_info.h>`.
- Depends on linker-provided section inputs plus any constants included from asm headers at preprocess time.

## Integration Points
- Shapes the final binary layout consumed later by boot code, unwind code, or vDSO mapping code.

## Risks
- Small section-order or export-list changes can turn into boot failures, wrong unwind ranges, or broken user-visible ABI.

## Test/Build Signals
- Build signal comes from successful generation or linkage of the declared targets and rules in this file.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
