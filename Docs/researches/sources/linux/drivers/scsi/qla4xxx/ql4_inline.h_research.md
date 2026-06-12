# Research: sources/linux/drivers/scsi/qla4xxx/ql4_inline.h

## Purpose
`ql4_inline.h` provides small inline helpers used across qla4xxx source files. It centralizes firmware DDB lookup, legacy interrupt enable/disable register operations, locked public wrappers for those operations, and CHAP entry type decoding.

## Important APIs/Data Structures
`qla4xxx_lookup_ddb_by_fw_index()` maps a firmware DDB index to a `struct ddb_entry *` through `ha->fw_ddb_index_map`, rejecting out-of-range indices and entries marked `INVALID_ENTRY`. `__qla4xxx_enable_intrs()` and `__qla4xxx_disable_intrs()` perform raw interrupt mask writes for 4010 versus 4022/4032 register layouts and update `AF_INTERRUPTS_ON`. `qla4xxx_enable_intrs()` and `qla4xxx_disable_intrs()` wrap those raw helpers with `ha->hardware_lock`. `qla4xxx_get_chap_type()` classifies a `struct ql4_chap_table` as `LOCAL_CHAP` or `BIDI_CHAP` based on its flags.

## Control Flow
DDB lookup is a guard-and-return helper used in interrupt and DDB event paths. Interrupt helpers branch on `is_qla4022(ha) | is_qla4032(ha)` to choose between `intr_mask` and `ctrl_status`, use `set_rmask()` or `clr_rmask()` for masked register writes, flush with a read-back, and set or clear the host interrupt flag. The public wrappers add spinlock acquisition and release.

## Dependencies
This header depends on `struct scsi_qla_host`, `struct ddb_entry`, `struct ql4_chap_table`, chip predicate macros, register helpers from the firmware definitions, MMIO accessors, bit operations, and constants such as `MAX_DDB_ENTRIES`, `INVALID_ENTRY`, `IMR_SCSI_INTR_ENABLE`, `CSR_SCSI_INTR_ENABLE`, `AF_INTERRUPTS_ON`, `LOCAL_CHAP`, and `BIDI_CHAP`.

## Integration Points
`qla4xxx_lookup_ddb_by_fw_index()` is used by response and AEN handling to connect firmware handles back to driver sessions. Interrupt enable/disable helpers are used by initialization, teardown, and error-recovery paths through `ha->isp_ops`. CHAP type decoding supports authentication table handling outside this header.

## Risks
These helpers execute in sensitive contexts. Lookup assumes the DDB map is maintained correctly by allocation/free paths; stale entries can misdirect completions or AENs. The raw interrupt helpers require callers to already hold `hardware_lock`; using the underscored versions without the lock can race with ISR and reset code. The chip-family test uses bitwise `|` rather than logical `||`, which is common in this driver but can be surprising if predicates ever gain side effects.

## Test/Build Signals
Build signals are inline compile coverage from all users. Runtime signals include correct DDB event routing, interrupts actually enabling/disabling on 40xx hardware, and no spurious completions due to stale DDB map entries. There is no standalone test target for this header.
