# Research: sources/linux/arch/m68k/kernel/bootinfo_proc.c

## Purpose
Captures bootloader-supplied m68k bootinfo records early, preserves a bounded copy, and exposes the saved blob through `/proc/bootinfo` once procfs and heap allocation are available.

## Important APIs/Data Structures
- Types: `struct proc_dir_entry`
- Call surface: `pr_err`, `pr_info`, `memcpy`, `kfree`, `arch_initcall`

## Control Flow
`save_bootinfo()` walks `struct bi_record` entries until `BI_LAST`, computes the total byte count, bounds-checks against the static staging buffer, and copies the raw bytes. Later, `init_bootinfo_procfs()` duplicates the saved buffer into heap memory and registers the proc entry via `arch_initcall()`.

## Dependencies
- Direct includes: `linux/fs.h`, `linux/init.h`, `linux/printk.h`, `linux/proc_fs.h`, `linux/slab.h`, `linux/string.h`, `asm/bootinfo.h`, `asm/byteorder.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/string.h`, `sources/linux/arch/m68k/include/uapi/asm/bootinfo.h`, `sources/linux/arch/m68k/include/uapi/asm/byteorder.h`

## Integration Points
It integrates with core kernel subsystems through the arch hooks or proc/init/build interfaces declared in this file. Within the listed subset, the most immediate neighbors are `string.h`, `bootinfo.h`, `byteorder.h`.

## Risks
The parser trusts each record size enough to advance through memory, so malformed early bootinfo can mis-size the copy before the final sentinel is seen. The staging buffer is fixed at 1536 bytes; oversized boot records are dropped with an error log.

## Test/Build Signals
Runtime signal is a readable `/proc/bootinfo` node plus the early log messages about saved size. Build coverage is minimal because the interesting behavior depends on early boot records and initcall sequencing.
