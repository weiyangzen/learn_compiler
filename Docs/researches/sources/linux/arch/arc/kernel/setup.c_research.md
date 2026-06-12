# Research: sources/linux/arch/arc/kernel/setup.c

## Purpose
Drives ARC architectural boot setup: U-Boot argument handling, CPU feature reporting and validation, early SMP/core/MMU/cache init, clock/timer setup, and `/proc/cpuinfo` reporting.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
The file decodes CPU BCRs into human-readable capability strings, validates build-time assumptions such as DCCM/ICCM sizing, chooses embedded versus external DTB and command-line policy, invokes early SMP/core/MMU/cache setup, initializes unwinding, and later exposes CPU information and topology through procfs and initcalls.

## Dependencies
- Includes: <linux/seq_file.h>, <linux/fs.h>, <linux/delay.h>, <linux/root_dev.h>, <linux/clk.h>, <linux/clocksource.h>, <linux/console.h>, <linux/module.h>

## Integration Points
Central boot orchestrator for this subset. It connects `head.S`, device-tree selection, SMP hooks, MMU/cache setup, machine callbacks, and procfs reporting.

## Risks
Configuration checks are intentionally fatal because the kernel must match hardware. Early-boot argument handling, DT selection, and feature decoding all happen before many recovery paths exist.

## Test/Build Signals
Exercised on every ARC boot. Build and runtime signals include successful DT parsing, feature logs, timer probe, and valid `/proc/cpuinfo` output.
