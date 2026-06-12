# Research: sources/linux/arch/mips/math-emu/me-debugfs.c

## Purpose
This file exposes the MIPS FPU emulator's per-CPU counters through debugfs and provides a self-clear interface for local counter reset.

## Important APIs/Data Structures
Important structures and entry points are the per-CPU `fpuemustats` object, `fpuemu_stat_get()` for summing a chosen field across online CPUs, `adjust_instruction_counter_name()` for translating structure-field underscores into dotted instruction names, `fpuemustats_clear_show()` for local reset, and the `debugfs_fpuemu()` initcall that creates the directory tree.

## Control Flow
Initialization creates a top-level `fpuemustats` debugfs directory, a `fpuemustats_clear` file, aggregate exception/operation counter files, and an `instructions/` subtree containing one file per emulated instruction mnemonic. Counter reads treat the file's private data as an offset into `struct mips_fpu_emulator_stats`, while the clear action zeros the current CPU's counters explicitly field by field.

## Dependencies
It depends on debugfs, per-CPU storage, the MIPS debugfs root directory, and the statistics structure declared by the FPU emulator interfaces. Visible compile-time dependencies include `<linux/cpumask.h>`, `<linux/debugfs.h>`, `<linux/fs.h>`, `<linux/init.h>`, `<linux/percpu.h>`, `<linux/types.h>`, `<asm/debug.h>`, `<asm/fpu_emulator.h>`, ....

## Integration Points
This file integrates directly with the rest of math-emu through the shared `struct mips_fpu_emulator_stats` layout and the `MIPS_FPU_EMU_INC_STATS()` sites that populate those counters elsewhere in the emulator.

## Risks
The maintenance risk is drift between the stats structure and the long hand-written file-creation/reset lists here. Adding a new stat without updating this file would silently omit it from debugfs or leave it uncleared, and the field-offset trick depends on the structure layout remaining stable.

## Test/Build Signals
Build signals are successful compilation against debugfs and MIPS debug infrastructure plus the `arch_initcall` registration. Runtime signals are visible debugfs nodes, plausible aggregate counts, and correct reset behavior for the local CPU's counters.
