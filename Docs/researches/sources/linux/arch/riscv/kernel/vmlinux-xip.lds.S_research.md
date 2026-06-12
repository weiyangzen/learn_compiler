# Research: sources/linux/arch/riscv/kernel/vmlinux-xip.lds.S

## Purpose
Linker script for execute-in-place RISC-V kernels. It defines the ROM-resident text/rodata image, the RAM-copied writable region, and the exported section boundaries the runtime boot code relies on.

## Important APIs/Data Structures
- `SECTIONS` script with markers such as `_xiprom`, `_exiprom`, `__data_loc`, `_sdata`, `_edata`, `_edata_loc`, and `_end`.
- Standard architecture section macros like `HEAD_TEXT_SECTION`, `INIT_TEXT_SECTION`, `RO_DATA`, `RW_DATA`, `BSS_SECTION`, and `PERCPU_SECTION`.
- Uses `AT(ADDR(...) - LOAD_OFFSET)` for writable sections copied from ROM to RAM.

## Control Flow
- Starts the image at `KERNEL_LINK_ADDR` and lays out text, rodata, and init rodata in ROM.
- Switches layout rules after `_exiprom`: writable data is placed at RAM virtual addresses but assigned ROM load addresses relative to `__data_loc`.
- Finishes with BSS, percpu, relocation data, debug sections, and discard rules.

## Dependencies
- Includes architecture linker macros and cache/page/thread constants.
- Implicitly depends on boot code honoring the computed ROM-to-RAM copy boundaries and section symbols.

## Integration Points
- Defines the addresses referenced by low-level startup, crash info, and memory-management code.
- The XIP-specific split between file load address and memory address is fundamental for boot and relocation behavior.

## Risks
- Small section ordering changes can break boot copy semantics, ro-after-init protection, or trap-vector placement.
- XIP builds are sensitive to `LOAD_OFFSET` arithmetic; mistakes can create silent corruption rather than clear compile errors.

## Test/Build Signals
- Validated primarily by successful kernel link and boot in XIP configurations.
- Symbol references from startup code provide indirect link-time checking, but runtime boot is the real signal.
