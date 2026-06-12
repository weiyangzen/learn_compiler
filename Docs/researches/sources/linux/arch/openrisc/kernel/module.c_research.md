# Research: sources/linux/arch/openrisc/kernel/module.c

## Purpose
Implements OpenRISC module relocation handling for `R_OR1K_*` ELF relocation records.

## Important APIs/Data Structures
- functions: `apply_relocate_add`
- data structures/types: `struct module`

## Control Flow
Module loading iterates relocation entries, decodes each `R_OR1K_*` kind, computes the relocated value against symbol/section addresses, and writes the result back into the module image.

## Dependencies
- Direct includes: `linux/moduleloader.h`, `linux/elf.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `apply_relocate_add`.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
Relocation handlers must reject unsupported relocation types and calculate patched values exactly, or modules will load with silent text/data corruption.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements. Loading relocatable modules that exercise `R_OR1K_*` records is the most direct runtime validation.
