# Research: sources/linux/drivers/scsi/qla4xxx/ql4_83xx.c

## Purpose
This file implements ISP83xx/8042-specific qla4xxx support: direct and indirect register access, flash reads, IDC driver locking and reset ownership, reset-template execution, firmware restart, interrupt control, mailbox queuing, ISP reset, pause-frame disable, and detach detection.

## Important APIs/data structures
Exported functions include `qla4_83xx_rd_reg()`, `qla4_83xx_wr_reg()`, indirect register accessors, flash read helpers, `qla4_83xx_drv_lock()`, `qla4_83xx_drv_unlock()`, IDC reset-control helpers, `qla4_83xx_can_perform_reset()`, `qla4_83xx_need_reset_handler()`, `qla4_83xx_get_idc_param()`, `qla4_83xx_read_reset_template()`, `qla4_83xx_start_firmware()`, interrupt enable/disable helpers, mailbox command processing, `qla4_83xx_isp_reset()`, `qla4_83xx_disable_pause()`, and `qla4_83xx_is_detached()`. Reset execution uses `qla4_83xx_reset_template` and entry formats from `ql4_83xx.h`.

## Control flow
Register access either hits the mapped base directly or programs a CRB window and reads/writes the wildcard register. Flash reads acquire a flash lock unless the caller uses the lockless variant during controlled restart. IDC lock acquisition retries, detects stale owners, and can force recovery. Reset flow reads and validates the reset template, processes STOP/INIT/START opcode sequences, optionally collects a minidump, copies the bootloader from flash to memory, marks firmware image source, then waits for command PEG initialization.

## Dependencies
The file depends on `ql4_def.h`, `ql4_version.h`, `ql4_glbl.h`, `ql4_dbg.h`, `ql4_inline.h`, register constants and template structures in `ql4_83xx.h`, qla4xxx 8xxx shared reset/minidump helpers, mailbox helpers, PCI device state flags, completions, jiffies timeouts, and kernel MMIO APIs.

## Integration points
`scsi_qla_host->isp_ops` points at these functions for ISP83xx hardware. BSG loopback diagnostics rely on 83xx port-config and IDC completion behavior. Sysfs dump-trigger code asks `qla4_83xx_can_perform_reset()` before taking reset ownership. Probe/recovery paths use reset-template loading, IDC timeout parameters, firmware start, interrupt control, mailbox submission, and device-state handling.

## Risks
The IDC lock/recovery path can affect peer PCI functions and must avoid stealing active locks incorrectly. Reset-template parsing trusts flash-provided entry sizes and opcodes after checksum validation. Several paths run while holding IDC locks but sleep or temporarily unlock to wait for peers. Flash reads require aligned addresses. `qla4_83xx_reset_seq_checksum_test()` is subtle and should be audited before changing checksum semantics.

## Test/build signals
Build signals are clean qla4xxx compilation with ISP83xx support. Runtime signals include successful flash template read, reset-template checksum pass, command PEG initialization, mailbox interrupts, firmware restart after reset, minidump collection when not graceful, loopback diagnostic completion, and no IDC lock recovery loops or reset-owner timeout messages.
