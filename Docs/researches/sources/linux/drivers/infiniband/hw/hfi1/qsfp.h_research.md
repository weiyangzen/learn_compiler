# Research: sources/linux/drivers/infiniband/hw/hfi1/qsfp.h

## Purpose

This header defines HFI1 QSFP constants, EEPROM offsets, helper macros, interrupt/status masks, cached QSFP state, and public I2C/QSFP access APIs. It encodes the SFF-8636 memory map details needed by platform tuning, cable-info handling, and debug code.

## Important APIs/Data Structures

- `QSFP_DEV`, `QSFP_PAGESIZE`, `QSFP_RW_BOUNDARY`, `QSFP_OFFSET_SIZE`, and `QSFP_MAX_NUM_PAGES` define I2C addressing and cache geometry.
- Pin masks such as `QSFP_HFI0_I2CCLK`, `QSFP_HFI0_I2CDAT`, `QSFP_HFI0_RESET_N`, and `QSFP_HFI0_MODPRST_N` describe ASIC QSFP pins.
- Offset macros identify power control, CDR control, technology, vendor, OUI, part number, revision, attenuation, serial, date, and checksum bytes.
- `QSFP_IS_ACTIVE()`, `QSFP_IS_ACTIVE_FAR()`, `QSFP_HAS_ATTEN()`, and `QSFP_IS_CU()` classify module technology nibbles.
- `struct qsfp_data` stores per-port QSFP state, work item, EEPROM cache, lock, interrupt/reset flags, limiting-active flag, and cache-valid/refresh flags.
- Public functions cover cache refresh, power-class decode, module presence, cable-info readout, generic I2C access, QSFP paged access, one-shot reads, and I2C setup/cleanup.

## Control Flow

- I2C setup code creates bus adapters using the pin masks and CSR-backed accessors.
- QSFP read/write code uses `QSFP_PAGE_SELECT_BYTE_OFFS`, `QSFP_PAGESIZE`, and `QSFP_RW_BOUNDARY` to translate linear addresses into page selection plus bounded transfers.
- Platform tuning inspects cached bytes at technology, power, CDR, EQ, and attenuation offsets to choose passive or active tuning behavior.
- Cable-info requests map the cache as five 128-byte ranges matching management-query expectations.

## Dependencies

- Requires kernel bit macros and HFI1 core structures through includers.
- The EEPROM offsets are based on SFF-8636 conventions referenced by comments in the header.
- Declared functions depend on `struct hfi1_pportdata`, `struct hfi1_devdata`, and `struct hfi1_asic_data`.

## Integration Points

- `qsfp.c` implements the declared APIs and uses the constants directly.
- `platform.c` depends on QSFP power, technology, attenuation, EQ, CDR, and control-byte offsets.
- Management and debug paths depend on `get_cable_info()`, `qsfp_dump()` through `hfi.h`, and raw I2C helpers.
- Link and chip code can use `qsfp_mod_present()` and `one_qsfp_read()` for module status.

## Risks

- EEPROM offsets are hardware/module ABI. A wrong offset can misread vendor information, power policy, or tuning controls.
- The cache shape stores upper pages as 128-byte chunks, not raw 256-byte QSFP pages; callers must use the mapping described in `qsfp.c`.
- Technology classification macros are bitmask encodings; adding module types requires care to avoid wrong active/passive/copper policy.
- `struct qsfp_data` flags are shared between interrupt/workqueue, tuning, and management paths, so updates must keep locking expectations intact.

## Test/Build Signals

- Build signal: changes here affect `qsfp.c`, `platform.c`, chip/link code, MAD cable-info handling, and debugfs.
- Runtime signal: module presence, cache refresh, platform tuning, and cable-info queries should agree on the same EEPROM byte meanings.
- Diagnostic signal: QSFP debug dumps should decode vendor and technology fields correctly from offsets defined here.
