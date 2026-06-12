# Research: sources/linux/drivers/scsi/qla2xxx/qla_nx2.h

## Purpose

`qla_nx2.h` defines the ISP8044-specific register map, firmware/reset constants, reset-template bytecode layouts, IDC lock metadata, flash access parameters, and minidump template formats used by `qla_nx2.c`. It is the companion hardware contract for the 8044 implementation path.

Unlike `qla_nx.h`, this header is narrower: most names are prefixed `QLA8044_` and describe the second-generation NX/8044 adapter behavior, including IDC coexistence, direct and indirect CRB registers, reset sequencing, PEX DMA minidump reads, and flash programming constraints.

## Important APIs/Data Structures

- IDC and lock constants: `QSNT_ACK_TOV`, `INTENT_TO_RECOVER`, `PROCEED_TO_RECOVER`, `IDC_LOCK_RECOVERY_*`, `QLA8044_DRV_LOCK*`, `QLA8044_FLASH_LOCK*`, and `QLA8044_IDC_DRV_CTRL` describe shared-driver lock ownership and recovery fields.
- Address helpers: `addr_in_range()` checks inclusive 64-bit address ranges for DDR/QDR validation; memory-space constants define PCIe, OCM, DDR, and QDR regions.
- Register macros: `QLA8044_CRB_DRV_ACTIVE`, `QLA8044_CRB_DEV_STATE`, `QLA8044_CRB_DRV_STATE`, `QLA8044_PEG_ALIVE_COUNTER`, `QLA8044_CMDPEG_STATE`, `QLA8044_ASIC_TEMP`, `QLA8044_CRB_WIN_FUNC(f)`, and flash control/status registers are the direct hardware vocabulary for `qla_nx2.c`.
- Flash constants: `QLA8044_FLASH_SECTOR_SIZE`, `QLA8044_FLASH_READ_RETRY_COUNT`, `QLA8044_FLASH_STATUS_READY`, `QLA8044_OPTROM_BURST_SIZE`, and erase/write command signatures define polling, sector, and burst-mode behavior.
- Reset-template structures: `struct qla8044_reset_template_hdr`, `struct qla8044_reset_entry_hdr`, `struct qla8044_poll`, `struct qla8044_rmw`, `struct qla8044_entry`, `struct qla8044_quad_entry`, and `struct qla8044_reset_template` model the restart template read from flash and interpreted by `qla8044_process_reset_template()`.
- Minidump structures: `struct qla8044_minidump_template_hdr`, `struct qla8044_minidump_entry_*`, `struct qla8044_pex_dma_descriptor`, and minidump entry constants such as `QLA8044_RDDFE`, `QLA8044_RDMDIO`, and `QLA8044_POLLWR` define the 8044 diagnostic dump ABI.
- Direct-register index enum: `enum qla_regs` maps logical register indices used by `qla8044_rd_direct()` and `qla8044_wr_direct()` onto `qla8044_reg_tbl[]` in `qla_nx2.c`; `CRB_REG_INDEX_MAX` bounds the table.

## Control Flow

This header has only one executable helper, `addr_in_range()`. Most control flow is implicit in data definitions:

- Reset-template opcodes (`OPCODE_WRITE_LIST`, `OPCODE_POLL_LIST`, `OPCODE_READ_MODIFY_WRITE`, `OPCODE_SEQ_END`, `OPCODE_TMPL_END`, and others) drive the reset interpreter in `qla_nx2.c`.
- IDC lock recovery constants describe a multi-step force-unlock protocol where a function advertises intent, waits, claims recovery ownership, unlocks, and clears recovery state.
- Minidump entry types and per-entry structures drive the capture switch in `qla8044_collect_md_data()`.
- Direct-register indices drive table lookups for safe access to a small set of common status and lifecycle registers.

## Dependencies

- Relies on Linux kernel integer types and attributes (`uint8_t`, `uint16_t`, `uint32_t`, `uint64_t`, `u64`, `__packed`, `bool`), supplied through qla2xxx includes.
- Uses `MIU_TA_CTL_*` flags and shared minidump/debug opcodes that are also present in the broader NX definitions from `qla_nx.h`.
- Assumes the implementation has access to `struct scsi_qla_host`, `struct qla_hw_data`, flash descriptor fields, reset-template storage, and minidump buffers through `qla_def.h`.

## Integration Points

- `qla_nx2.c` includes this header through qla2xxx definitions and uses nearly every major section: IDC lock registers, flash direct-window registers, reset template structures, direct register indices, minidump entry structs, and PEX DMA descriptor layout.
- Firmware restart reads a `qla8044_reset_template_hdr` at `QLA8044_RESET_TEMPLATE_ADDR`, validates `RESET_TMPLT_HDR_SIGNATURE`, and interprets entries using the opcode constants.
- Flash read/write paths depend on sector size, burst dword limits, SPI control flags, and status polling constants defined here.
- Watchdog and device-state handling depend on IDC, PEG alive counter, HALT status, device state, and temperature register definitions.
- Minidump capture stores and reads `saved_state_array`, `capture_size_array`, and `ocm_window_reg` from `struct qla8044_minidump_template_hdr`.

## Risks

- Packed reset and minidump structures are external binary contracts. Small changes to field order, size, or packing would break flash template parsing.
- `addr_in_range()` is inclusive; callers that pass the wrong max address could allow out-of-range MIU writes or reject valid firmware regions.
- Register offsets are not self-validating. Bad values can affect shared IDC state, flash protection, reset sequencing, or firmware dump capture.
- The direct-register enum must remain synchronized with `qla8044_reg_tbl[]` and `CRB_REG_INDEX_MAX`; mismatch would silently redirect logical register reads/writes.
- Lock and reset constants coordinate multiple PCI functions. Incompatible changes can cause multi-function deadlock, unintended force unlocks, or missed reset/quiesce acknowledgements.

## Test/Build Signals

- Build signals include successful compilation of `qla_nx2.c` and any file using `struct qla8044_reset_template`, minidump entries, or direct-register indices.
- Runtime signals include successful IDC lock/unlock, reset template load and checksum validation, firmware restart, flash optrom read/write, and minidump collection.
- Failure logs from `qla_nx2.c` paths, especially register-window failures, flash-status polling failures, reset-template checksum errors, and minidump skipped entries, are the main behavioral diagnostics.
- Hardware-backed testing is important because most definitions map directly to device registers and firmware-provided binary templates.
