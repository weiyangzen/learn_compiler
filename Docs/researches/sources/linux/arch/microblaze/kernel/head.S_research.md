# Research: sources/linux/arch/microblaze/kernel/head.S

## Purpose
Contains the earliest MicroBlaze boot assembly: machine-state sanitization, FDT and command-line copying, initial TLB programming, MMU enablement, and handoff into C initialization.

## Important APIs/Data Structures
Defines `_start`, `real_start`, `_copy_fdt`, `_copy_command_line`, TLB sizing/setup labels, `turn_on_mmu`, and `kernel_load_context`. It also allocates `swapper_pg_dir` and uses `_fdt_start`, `cmd_line`, and kernel image section symbols.

## Control Flow
The code clears MSR and stack-protection registers, probes whether MSR instructions exist, validates or clears the bootloader FDT pointer, copies a DTB into the built-in reserved area, optionally copies the command line into the `.data` buffer, invalidates all TLBs, computes one or two large pinned TLB mappings that cover the kernel image and low memory, programs them, enables translation, and continues into the C-side initialization sequence.

## Dependencies
Depends on MMU constants, page size/macros, OF DT header constants, section symbols from the linker script, and setup symbols such as `COMMAND_LINE_SIZE`.

## Integration Points
Hands off to later setup code in `setup.c` and `mm/init.c`. Its TLB sizing assumptions are consumed by later `kernel_tlb` bookkeeping.

## Risks
Any error here prevents boot entirely. The code performs manual endianness-sensitive FDT validation and manual kernel coverage TLB sizing, both of which are brittle to ABI or layout changes.

## Test/Build Signals
Runtime signals are early boot success, printed FDT/ramdisk logs later in `machine_early_init()`, and correct MMU bring-up. Build signal is that `vmlinux.lds.S` uses `HEAD_TEXT`.
