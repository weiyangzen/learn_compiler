# Research: sources/linux/drivers/scsi/qla2xxx/qla_dbg.c

## Purpose

`qla_dbg.c` implements the qla2xxx driver's firmware dump and diagnostic logging paths. The first half captures hardware state from QLogic Fibre Channel adapters across multiple chip generations, including 2100/2200, 2300, 24xx, 25xx, 81xx, and 83xx layouts. The second half formats driver log/debug messages, integrates with the `qla` tracepoint, and provides small helpers for mailbox and buffer dumps.

The firmware dump path is failure-diagnostics code: it pauses or resets adapter firmware, reads MMIO register windows and RISC memory, copies queue/offload buffers, records progress flags, and posts a firmware-dump uevent when capture succeeds.

## Important APIs and Data Structures

- `qla2xxx_dump_fw(scsi_qla_host_t *vha)` is the generic entry point. It takes `ha->hardware_lock`, then dispatches through `vha->hw->isp_ops->fw_dump`.
- Generation-specific dump entry points are `qla2100_fw_dump`, `qla2300_fw_dump`, `qla24xx_fw_dump`, `qla25xx_fw_dump`, `qla81xx_fw_dump`, and `qla83xx_fw_dump`.
- `qla2xxx_prep_dump` fills the common `struct qla2xxx_fw_dump` header with firmware version, firmware attributes, and PCI IDs in big-endian dump format.
- `qla24xx_dump_ram` and `qla27xx_dump_mpi_ram` use mailbox commands and a DMA scratch buffer (`ha->gid_list`) to copy RISC/MPI memory chunks into the dump.
- `qla2xxx_dump_ram` performs the equivalent extended RISC RAM dump for older 2xxx register layouts.
- `qla24xx_pause_risc` and `qla24xx_soft_reset` manipulate 24xx-style HCCR/control-status registers and set `ha->fw_dump_cap_flags` bits such as `RISC_PAUSE_CMPL`, `DMA_SHUTDOWN_CMPL`, `ISP_RESET_CMPL`, and `RISC_RDY_AFT_RESET`.
- Optional chain writers include `qla25xx_copy_fce`, `qla25xx_copy_exlogin`, `qla81xx_copy_exchoffld`, `qla25xx_copy_mq`, `qla25xx_copy_mqueues`, and `qla2xxx_copy_atioqueues`.
- Logging APIs exported from this file are `ql_dbg`, `ql_dbg_pci`, `ql_dbg_qp`, `ql_log`, `ql_log_pci`, `ql_dump_regs`, and `ql_dump_buffer`.

## Control Flow

Firmware dump control flow starts with an adapter-specific `fw_dump` callback. Each generation path asserts `ha->hardware_lock`, rejects missing dump buffers, and refuses to overwrite an already-collected dump. Newer paths mark firmware stopped through `QLA_FW_STOPPED`, fill the common header, pause RISC, snapshot register banks, perform a soft reset, dump code RAM and external memory, then append queues and optional chains.

Older 2100/2300 dumps use 16-bit register accesses and mailbox command loops. The 2100 path reads RISC RAM one word at a time using `MBC_READ_RAM_WORD`; the 2300 path uses the shared extended RAM dump helper for RISC, stack, and data RAM. Both copy request and response queues after memory capture.

24xx and later dumps share a larger 32-bit register-window pattern through `qla24xx_read_window`. 25xx and 81xx extend the 24xx shape with host/RISC, PCIe, auxiliary sequence, larger FPM/frame-buffer ranges, multi-queue registers, FCE chains, and offload chains. 83xx adds still more register windows plus a fallback when soft reset fails: it tries a stronger reset sequence and may skip memory dumping while still copying queues if the mailbox never clears.

After each dump attempt, `qla2xxx_dump_post_process` logs the outcome. On success it sets `ha->fw_dumped = true` and posts `QLA_UEVENT_CODE_FW_DUMP`; on failure it clears `fw_dumped`.

Logging flow is independent of dump capture. `ql_dbg*` routines first emit to kernel tracing through `ql_ktrace` when enabled, then honor `ql_mask_match`. `ql_log*` routines are governed by `ql_errlev`, select kernel severity by log level, and always use `ql_dbg_prefix` for consistent `qla2xxx [pci]-id:host:` prefixes.

## Dependencies

- Includes `qla_def.h` for host/hardware structures, MMIO register wrappers, mailbox constants, adapter predicates, queue structures, and dump status bits.
- Includes `<linux/delay.h>` for polling delays and `<trace/events/qla.h>` with `CREATE_TRACE_POINTS` to define qla tracepoints.
- Depends on memory and DMA fields in `struct qla_hw_data`: `fw_dump`, `fw_dump_len`, `chain_offset`, `fw_memory_size`, `gid_list`, `gid_list_dma`, request/response queue maps, target ATIO queue state, FCE/EFT/offload buffers, mailbox flags, and hardware register bases.
- Depends on external helpers/macros such as `qla_pci_disconnected`, `qla2x00_gid_list_size`, `qla2x00_post_uevent_work`, `ISP_QUE_REG`, `QLA_FW_STOPPED`, and chip capability macros.

## Integration Points

- The generic dump entry point is selected through `ha->isp_ops->fw_dump`, so adapter probe/setup code must wire the correct generation-specific function.
- Firmware dump buffers are interpreted according to the structures in `qla_dbg.h`; user-space dump consumers depend on the byte order, field ordering, fixed-size areas, and chain markers written here.
- Kernel logs and tracepoints are used across the driver through `ql_dbg`, `ql_log`, and related wrappers declared in `qla_dbg.h`.
- `ql_dump_regs` reads mailbox registers using the correct register family and is a small diagnostic integration point for any path that has a `vha`.
- Successful firmware dumps integrate with udev/user space through `qla2x00_post_uevent_work(vha, QLA_UEVENT_CODE_FW_DUMP)`.

## Risks

- The dump routines do extensive MMIO while the adapter is unhealthy; missed timeouts, PCI disconnects, or incorrect generation predicates can hang or corrupt diagnostic capture.
- Pointer arithmetic on `void *` and manual chain length tracking assumes GNU C semantics and correctly precomputed dump buffer/chain sizes.
- Dump layouts are ABI-like: changing register order, endian conversion, or chain marker values can break dump parsers.
- `qla24xx_copy_eft` returns an advanced pointer but several callers ignore the return value; this is acceptable only because chain data is written at `ha->chain_offset`, not directly after EFT, and because dump-size accounting is based on chain end.
- The mailbox polling helpers reuse `ha->gid_list` as scratch DMA storage; concurrent mailbox/DMA use must be excluded by the hardware lock and dump context.
- Logging uses printf-format varargs and tracepoint varargs; prototype attributes reduce but do not eliminate risk if wrappers are changed.

## Test and Build Signals

- Compile coverage should catch missing prototypes, incorrect struct field names, format-string mismatches, and tracepoint definition problems.
- Sparse/endian checking is valuable because this file mixes CPU, little-endian MMIO, and big-endian dump storage using casts such as `(__force __be32)`.
- Runtime validation requires hardware or fault-injection paths: trigger firmware dumps on each supported adapter family, then verify dump length, chain markers, and post-dump uevent behavior.
- Useful negative signals include timeout logs from `qla2xxx_dump_post_process`, missing `RISC_*_CMPL` bits in `fw_dump_cap_flags`, mailbox timeout returns, or repeated "previously dumped" warnings.
- Logging behavior can be smoke-tested by toggling `ql2xextended_error_logging`, enabling the qla tracepoint, and checking that `ql_dbg`, `ql_log`, `ql_dbg_pci`, and `ql_dbg_qp` prefixes contain expected device and message IDs.
