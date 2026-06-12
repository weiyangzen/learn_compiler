# Research: sources/linux/arch/loongarch/kernel/head.S

## Purpose
Contains the earliest LoongArch kernel entry code, including image headers, relocation handoff, BSS clearing, and secondary CPU bootstrap entry.

## Important APIs/Data Structures
Referenced routines: `SYM_DATA`. Assembly labels/macros: `kernel_entry`, `smpboot_entry`.

## Control Flow
Primary assembly entry labels are `kernel_entry`, `smpboot_entry`. The path starts at `kernel_entry`, establishes direct-map mode, clears `.bss`, snapshots firmware arguments, initializes the bootstrap stack, optionally relocates/randomizes the image, and finally branches into `start_kernel`; under `CONFIG_SMP` it also exposes `smpboot_entry` for secondary CPUs. Conditional assembly paths are gated by `CONFIG_EFI_STUB`, `CONFIG_PAGE_SIZE_4KB`, `CONFIG_RELOCATABLE`, `CONFIG_RANDOMIZE_BASE`, `CONFIG_KASAN`, `CONFIG_SMP`.

## Dependencies
Direct dependencies visible in this file include `linux/init.h`, `linux/threads.h`, `asm/addrspace.h`, `asm/asm.h`, `asm/asmmacro.h`, `asm/bug.h`, `asm/regdef.h`, `asm/loongarch.h`, `asm/stackframe.h`, `efi-header.S`. Important configuration gates are `CONFIG_EFI_STUB`, `CONFIG_PAGE_SIZE_4KB`, `CONFIG_RELOCATABLE`, `CONFIG_RANDOMIZE_BASE`, `CONFIG_KASAN`, `CONFIG_SMP`. Assembly dependencies are particularly sensitive to matching offsets/macros from architecture headers such as register definitions, CSR bit encodings, and stack-frame layout macros.

## Integration Points
It is on the most latency-sensitive kernel entry boundary and must stay synchronized with `struct pt_regs`, thread-info flags, and the generated asm offsets.

## Risks
This code is tightly ABI-coupled: register-save order, offsets, and unwind metadata must stay synchronized with C-visible layouts and tooling expectations. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_EFI_STUB`, `CONFIG_PAGE_SIZE_4KB`, `CONFIG_RELOCATABLE`, `CONFIG_RANDOMIZE_BASE`, `CONFIG_KASAN`, `CONFIG_SMP`.

## Test/Build Signals
Build confidence comes from successful assembly plus boot/exception smoke tests, because many failures only surface when the CPU actually enters the corresponding vector or save/restore path.
