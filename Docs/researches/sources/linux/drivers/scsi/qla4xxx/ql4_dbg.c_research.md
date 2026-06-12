# Research: sources/linux/drivers/scsi/qla4xxx/ql4_dbg.c

## Purpose
This file provides qla4xxx debug dump helpers for buffers, legacy adapter registers, and 8xxx PEG halt/status registers.

## Important APIs/data structures
The exported helpers are `qla4xxx_dump_buffer()`, `qla4xxx_dump_registers()`, and `qla4_8xxx_dump_peg_reg()`. They read from `scsi_qla_host` register mappings, adapter-family predicates, `isp_reg`, 82xx/83xx register maps, and qla4xxx direct/indirect register helpers.

## Control flow
`qla4xxx_dump_buffer()` prints a hex table in 16-byte rows. `qla4xxx_dump_registers()` chooses an ISP8022 mailbox-only path or dumps legacy ISP40xx mailbox, flash, control, queue, NVRAM/semaphore, and port registers, switching pages for 4022/4032 page-one values. `qla4_8xxx_dump_peg_reg()` prints PEG halt status and, for ISP8022, multiple PEG network program counters.

## Dependencies
The implementation depends on `ql4_def.h`, `ql4_glbl.h`, `ql4_dbg.h`, `ql4_inline.h`, MMIO accessors, adapter-family helpers, register structures from firmware headers, and printk/ql4_printk logging.

## Integration points
These helpers are called from error, diagnostic, and recovery paths to provide kernel-log state. They complement BSG/sysfs firmware dump mechanisms by exposing lightweight register snapshots without copying dump buffers to user space.

## Risks
Register reads may be unsafe or meaningless if the PCI channel is offline, the adapter is detached, or reset is in progress. The code uses bitwise `|` instead of logical `||` in family checks for 4022/4032, which works for boolean-like helpers but is easy to misread. Excessive printk output can flood logs on repeated errors.

## Test/build signals
Build signals are successful linking of debug helpers. Runtime signals include coherent register output on each supported adapter family, no faults during debug dumps around reset paths, and appropriate PEG halt information for 8022 versus 8032/8042 devices.
