# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/dump.c

## Purpose
`dump.c` prints firmware, ROM/IML, and hardware error logs to the kernel log and provides a small helper to probe firmware error table validity. It is the human-readable error-log companion to binary coredump generation in `dbg.c`.

## Important APIs/data structures
- Error table layouts: `struct iwl_error_event_table`, `struct iwl_umac_error_event_table`, `struct iwl_tcm_error_event_table`, and `struct iwl_rcm_error_event_table`.
- Exported functions: `iwl_fwrt_dump_error_logs()` and `iwl_fwrt_read_err_table()`.
- Per-engine dump helpers read LMAC, UMAC, TCM, RCM, IML/ROM, FSEQ, program counter, and scratch-register state.

## Control flow
`iwl_fwrt_dump_error_logs()` first verifies the device is enabled. It dumps LMAC0, optional LMAC1, UMAC, TCM/RCM engines, IML/ROM state, FSEQ registers, device-family-specific PC data, and BZ function scratch state.

LMAC dumping selects the error table base from transport debug TLVs or fallback firmware init/runtime error-log pointers. It handles hardware-error sentinel reads by resetting and reactivating the NIC before reading the full table. UMAC dumping also detects the `FW_SYSASSERT_PNVM_MISSING` error and prints the expected PNVM filename.

`iwl_fwrt_read_err_table()` reads only the table valid flag and error ID from a base address, returns whether the table is valid, and optionally stores the error ID.

## Dependencies
- Transport memory/PRPH/CSR accessors and reset/activation hooks.
- Firmware assert string lookup from `img.c`.
- PNVM filename helper from `pnvm.h`.
- Device-family constants and debug table addresses from `iwl_trans` and runtime state.

## Integration points
- Used by assert/error handling paths before or alongside binary dump collection.
- Error IDs saved into `fwrt->dump.umac_err_id` and `fwrt->dump.lmac_err_id[]` are later included in dump metadata.
- Scripts rely on some printed LMAC output formatting, as noted by the source comment.

## Risks
- Struct member order is ABI-sensitive because tables are read with u32-sized IO accesses; adding fields incorrectly can corrupt interpretation.
- Error-log dumping can reset/reactivate the NIC when a hardware-error value is seen, so callers must tolerate that side effect.
- Missing base addresses suppress engine-specific dumps, which can hide useful diagnostics if TLV parsing failed earlier.

## Test/build signals
- Build should validate packed table definitions and endianness conversions.
- Runtime signals include expected "Start IWL Error Log Dump", firmware version, assert descriptions, and PNVM-missing guidance when applicable.
- Hardware coverage should include pre-22000, 22000+, and BZ device-family branches.
