# Research: sources/linux/drivers/misc/lkdtm/core.c

## Purpose
This file is the LKDTM module coordinator. It exposes crash triggers through debugfs and optional module parameters, maps requested crash type names to category functions, and optionally arms kprobe-backed crashpoints so a crash action occurs after a configured hit count.

## Important APIs/Data Structures
The central structures are `struct crashpoint`, `struct crashtype`, and `struct crashtype_category`. `crashpoints[]` defines `DIRECT` and, with `CONFIG_KPROBES`, symbols such as `do_IRQ`, `handle_irq_event`, and `submit_bh`. `crashtype_categories[]` imports category tables from LKDTM subfiles. Module parameters `cpoint_name`, `cpoint_type`, `cpoint_count`, and `recur_count` configure boot/module-time behavior.

## Control Flow
`lkdtm_module_init()` validates parameter pairing, finds the requested crashtype/crashpoint, initializes category state, creates `/sys/kernel/debug/provoke-crash`, and installs one file per crashpoint. Writing a crashtype name to `DIRECT` calls `lkdtm_do_action()` immediately. Writing to a kprobe crashpoint registers its probe; `lkdtm_kprobe_handler()` decrements `crash_count` and runs the action when it reaches zero. Exit removes debugfs, unregisters any kprobe, and calls category cleanup.

## Dependencies
It depends on debugfs, module parameters, user copy helpers, kprobes when enabled, and LKDTM category symbols declared in `lkdtm.h`.

## Integration Points
All LKDTM category files integrate by exporting `struct crashtype_category` tables. Debugfs users trigger tests by writing category names to crashpoint files.

## Risks
Inputs intentionally trigger crashes, memory corruption, warnings, or protection failures. Kprobe symbol availability is architecture/config dependent. The direct path accepts any registered crashtype without kprobes.

## Test/Build Signals
Build coverage depends on `CONFIG_LKDTM`, `CONFIG_DEBUG_FS`, and optional `CONFIG_KPROBES`. Runtime success is usually a controlled crash, warning, or `FAIL`/expected-config message in the kernel log.
