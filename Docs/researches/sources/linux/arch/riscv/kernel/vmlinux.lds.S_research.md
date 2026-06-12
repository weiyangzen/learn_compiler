# Research: sources/linux/arch/riscv/kernel/vmlinux.lds.S

## Purpose
Primary RISC-V kernel linker script for non-XIP kernels. It defines section ordering, relocation-related areas, init/data boundaries, ro/rw separation, and architecture-specific exported symbols.

## Important APIs/Data Structures
- `SECTIONS` block with symbols `_start`, `_text`, `__init_begin`, `__init_end`, `_sdata`, `_edata`, and `_end`.
- Architecture macros such as `HEAD_TEXT_SECTION`, `RO_DATA`, `RW_DATA`, `BSS_SECTION`, `PERCPU_SECTION`, `MODINFO`, and `ELF_DETAILS`.
- Relocation and EFI-related sections: `.rel.dyn`, `.rela.dyn`, `.alternative`, optional PE/COFF padding and size symbols.

## Control Flow
- Places head text and main `.text` first at `KERNEL_LINK_ADDR`.
- Builds a separated init text/init data region with explicit start/end symbols.
- Lays out runtime constants, percpu data, relocation tables, alternative instruction sections, rodata, writable data, GOT, and relocatable/EFI extras.
- Ends with BSS, debug data, module info, ELF details, and `.riscv.attributes`.

## Dependencies
- Depends on shared linker macros and `image-vars.h`.
- Tied to config options like `CONFIG_EFI` and `CONFIG_RELOCATABLE`.

## Integration Points
- Startup, relocation, module loading, alternatives, and crash tooling all depend on the symbol contract defined here.
- The vmcore info code reports constants derived from this memory layout.

## Risks
- Section reordering can break relocation, EFI packaging, init memory reclaim, or ro/rw protection assumptions.
- The script encodes many config-dependent branches, so rarely used combinations are regression-prone.

## Test/Build Signals
- The linker is the immediate validator; unresolved section/symbol misuse surfaces at build time.
- Boot, relocation, and EFI entry behavior are the deeper runtime checks.
