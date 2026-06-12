# Research: sources/linux/arch/arm/boot/compressed/vmlinux.lds.S

## Purpose
Defines the linker layout for the ARM compressed kernel image, including section placement, zImage metadata, GOT/BSS constraints, EFI data exceptions, and alignment rules required by the early boot assembly.

## Important APIs/Data Structures
Important exported symbols include `_start`, `_text`, `_table_start`, `_table_end`, `__piggy_size_addr`, `_got_start`, `_got_end`, `_edata`, `_edata_real`, `_magic_sig`, `_magic_start`, `_magic_end`, `_magic_table`, `__bss_start`, and `_end`. The `.table` section stores the zImage metadata consumed by loaders and boot code.

## Control Flow
The script first discards unsupported relocation/debug/data sections, then lays out `.text`, `.table`, `.rodata`, and `.piggydata`, followed by GOT and optional EFI `.data`. It finishes with a NOLOAD marker for the true image end, a `.bss` region, and a dedicated stack section. An `ASSERT` enforces that no unexpected loadable section sneaks in after `_edata`.

## Dependencies
Depends on `<asm/vmlinux.lds.h>` and configuration symbols such as `CONFIG_EFI_STUB`, `TEXT_START`, `TEXT_OFFSET`, and `MALLOC_SIZE`. It must remain consistent with symbol expectations hard-coded in `head.S` and with the payload placement performed by `piggy.S`.

## Integration Points
The linker script is the structural contract for the whole decompressor. Boot assembly uses its symbols for relocation, BSS clearing, GOT fixups, stack setup, magic-number publication, and payload-size calculations. The EFI stub also relies on its special writable-data allowance.

## Risks
This file is highly coupled to early boot assembly offsets and to the position-independent decompressor requirement. Introducing writable data outside the EFI exception, shifting section ordering, or breaking alignment guarantees can make relocation or boot metadata silently wrong.

## Test/Build Signals
The strongest build-time signal is the explicit `ASSERT(_edata_real == _edata, "error: zImage file size is incorrect")`. Link failures also surface if unexpected `.data` is emitted. Runtime success shows up as correct loader-visible metadata and valid relocation/GOT behavior in `head.S`.
