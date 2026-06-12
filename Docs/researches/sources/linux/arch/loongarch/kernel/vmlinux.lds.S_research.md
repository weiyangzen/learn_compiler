# Research: sources/linux/arch/loongarch/kernel/vmlinux.lds.S

## Purpose
This is the LoongArch kernel linker script. It defines the final layout of text, init, rodata, data, BSS, relocation tables, optional EFI metadata, and ORC unwind tables in the `vmlinux` image.

## Important APIs/Data Structures
The file defines output sections and linker symbols such as `_text`, `_stext`, `_etext`, `__init_begin`, `__init_end`, `_sdata`, `_edata`, and `_end`. It also places architecture-specific sections like `.altinstructions`, `.la_abs`, and `ORC_UNWIND_TABLE`, and declares the ELF entry point `kernel_entry`.

## Control Flow
There is no runtime control flow, but the section order is architectural control over boot and runtime expectations: head text first, core text, init text/data, rodata, writable data, relocation metadata, ORC unwind metadata, and finally BSS/discards. Conditional blocks include module-independent ORC support, relocatable-kernel absolute relocation data, and EFI header symbol emission.

## Dependencies
It depends heavily on `asm-generic/vmlinux.lds.h`, LoongArch offset headers, `image-vars.h`, and ORC lookup macros. The script must stay aligned with boot code, exception tables, the ORC unwinder, EFI stub logic, and PE/COFF alignment requirements.

## Integration Points
`unwind_orc.c` consumes the emitted ORC sections, alternative instruction patching consumes `.altinstructions`, EFI consumers read `_kernel_*` symbols, and the boot path starts at `kernel_entry`. The BSS-first placement of `swapper_pg_dir` also integrates with early MMU bring-up requirements.

## Risks
Small linker-script changes can break boot, unwind metadata lookup, relocation processing, or EFI image parsing. Section alignment choices are architecture-specific, especially the 64K PE/COFF segment alignment and the placement of early page tables.

## Test/Build Signals
The primary signals are successful kernel linkage and correct boot/runtime behavior. Breakage usually appears as link failures, malformed unwind tables, relocation failures on relocatable kernels, or early boot faults due to misplaced sections.
