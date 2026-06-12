# Research: sources/linux/drivers/scsi/qla2xxx/qla_dbg.h

## Purpose

`qla_dbg.h` defines the binary firmware dump formats, optional dump-chain records, debug/logging levels, logging prototypes, and dump helper prototypes for the qla2xxx driver. It is the contract between dump-producing code in `qla_dbg.c`, the rest of the driver, and any tooling that consumes qla2xxx firmware dump buffers.

## Important APIs and Data Structures

- `struct qla2xxx_fw_dump` is the common dump header. It records a signature, version, firmware version/attributes, PCI IDs, fixed/memory/queue/EFT sizes and addresses, header size, then a union of chip-specific dump bodies.
- Chip-specific dump bodies include `qla2100_fw_dump`, `qla2300_fw_dump`, `qla24xx_fw_dump`, `qla25xx_fw_dump`, `qla81xx_fw_dump`, and `qla83xx_fw_dump`.
- Dump body fields are intentionally fixed-width endian types (`__be16`, `__be32`, `__be64`) because dumps are stored in a portable binary representation rather than native CPU layout.
- `EFT_*` and `FCE_*` macros define extended firmware trace and Fibre Channel event buffer sizing. `fce_calc_size(b)` computes the variable FCE byte count from a buffer count.
- Chain structures include `qla2xxx_fce_chain`, `qla2xxx_offld_chain`, `qla2xxx_mq_chain`, `qla2xxx_mqueue_header`, and `qla2xxx_mqueue_chain`.
- Chain type markers are `DUMP_CHAIN_FCE`, `DUMP_CHAIN_MQ`, `DUMP_CHAIN_QUEUE`, `DUMP_CHAIN_EXLOGIN`, `DUMP_CHAIN_EXCHG`, `DUMP_CHAIN_LAST`, and `DUMP_CHAIN_VARIANT`.
- Log levels are `ql_log_fatal`, `ql_log_warn`, `ql_log_info`, and `ql_log_all`.
- Debug masks include `ql_dbg_init`, `ql_dbg_mbx`, `ql_dbg_disc`, `ql_dbg_io`, `ql_dbg_dpc`, `ql_dbg_async`, `ql_dbg_timer`, `ql_dbg_user`, `ql_dbg_taskm`, `ql_dbg_aer`, `ql_dbg_multiq`, `ql_dbg_p3p`, `ql_dbg_vport`, `ql_dbg_buffer`, `ql_dbg_misc`, `ql_dbg_verbose`, `ql_dbg_tgt`, `ql_dbg_tgt_mgt`, `ql_dbg_tgt_tmr`, `ql_dbg_tgt_dif`, `ql_dbg_edif`, and `ql_dbg_unsol`.
- Public logging prototypes are declared with GCC printf-format attributes: `ql_dbg`, `ql_dbg_pci`, `ql_dbg_qp`, `ql_log`, and `ql_log_pci`.
- Dump helper prototypes expose `qla27xx_dump_mpi_ram`, `qla24xx_dump_ram`, `qla24xx_pause_risc`, and `qla24xx_soft_reset`.

## Control Flow

This header has no standalone runtime control flow, but it shapes the control flow in `qla_dbg.c`. A dump writer chooses one union member in `struct qla2xxx_fw_dump` based on adapter generation, fills fixed fields, then optionally appends chains after the fixed dump body. The chain variant bit in `version` tells consumers that extra chain records exist, and the last chain has `DUMP_CHAIN_LAST` ORed into its type.

Debug/log control flow is encoded through inline and macro helpers. `ql_mask_match` maps the legacy value `ql2xextended_error_logging == 1` to `QL_DBG_DEFAULT1_MASK`, then requires the requested level bits to be enabled. `ql_mask_match_ext` applies the same rule to a caller-supplied tunable. `ql_ktrace` prepares a prefixed trace message only when the `qla` trace event is enabled and, for debug messages, when the ktrace debug tunable allows the level.

`QLA_TRACE_ENABLE` is compiled to `trace_array_set_clr_event(_tr, "qla", NULL, true)` while `QLA_ENABLE_KERNEL_TRACING` is defined.

## Dependencies

- Includes `qla_def.h`, so all qla2xxx core types and register definitions are visible before the dump structures and logging prototypes.
- Uses `QLA_MQ_SIZE`, `struct qla_hw_data`, `struct device_reg_24xx`, `struct qla_qpair`, and `scsi_qla_host_t` from the broader qla2xxx headers.
- Uses global tunables declared elsewhere, notably `ql2xextended_error_logging` and `ql2xextended_error_logging_ktrace`.
- Uses the qla trace event symbol `trace_ql_dbg_log_enabled()` and `trace_ql_dbg_log()` made available by trace event headers included from the implementation side.
- Uses kernel trace-array support through `trace_array_set_clr_event` in `QLA_TRACE_ENABLE`.

## Integration Points

- `qla_dbg.c` is the primary implementation user. It fills every dump structure declared here and implements the logging prototypes.
- Other qla2xxx modules include this header indirectly through `qla_def.h` or directly to call `ql_dbg`, `ql_log`, and dump helpers.
- Firmware dump allocation and length calculations elsewhere in the driver must match `sizeof(struct qla2xxx_fw_dump)` and the variable-length areas represented by trailing arrays such as `data_ram[1]`, `ext_mem[1]`, and `queue_dump[]`.
- User-space dump tools depend on the chain type constants and chip-specific struct layouts to decode captures.

## Risks

- This header includes `qla_def.h`, while `qla_def.h` also includes `qla_dbg.h` later in the full include graph in many driver setups; include guards and ordering must prevent recursive type-resolution failures.
- The dump structures are binary contracts. Field reordering, type-size changes, or endian annotation changes can silently break existing dump decoders.
- Trailing one-element arrays and flexible arrays require careful allocation math in code outside this header.
- `ql_ktrace` assumes a local `pbuf` object is available and uses `ARRAY_SIZE(pbuf)`; calling it with anything other than an actual array would be unsafe.
- The debug mask comment notes that `ql2xextended_error_logging` is signed, so adding masks above `0x40000000` can introduce sign/compatibility bugs.

## Test and Build Signals

- A normal kernel build should verify format attributes, prototype consistency, trace macro availability, and struct references such as `QLA_MQ_SIZE`.
- Endian-aware tooling should be run for any changes to dump fields because `__be16` and `__be32` are part of the on-disk/in-memory dump contract.
- ABI validation should compare `sizeof` and field offsets for each dump structure before and after edits.
- Runtime signals come from successful firmware dump parsing: correct signature/version, expected fixed-size body, valid optional chain sequence, and a single chain marked with `DUMP_CHAIN_LAST`.
- Logging changes can be validated by enabling/disabling debug masks and qla tracing and checking whether messages appear only at the intended levels.
