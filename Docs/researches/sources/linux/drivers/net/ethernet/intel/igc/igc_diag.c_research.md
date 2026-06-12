# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_diag.c

## Purpose
`igc_diag.c` implements ethtool-facing diagnostic helpers for register, EEPROM/NVM checksum, and link self-tests. It provides the concrete tests used by `igc_ethtool_diag_test()` during online and offline diagnostics.

## Important APIs/Data Structures
The exported functions are `igc_reg_test(struct igc_adapter *adapter, u64 *data)`, `igc_eeprom_test(struct igc_adapter *adapter, u64 *data)`, and `igc_link_test(struct igc_adapter *adapter, u64 *data)`. The static `reg_test[]` table describes register offsets, array lengths, test types, masks, and writable bits for register validation.

The helper functions `reg_pattern_test()` and `reg_set_and_check()` preserve the previous register value, write test values through `wr32`, read them back through `rd32`, compare only masked bits, report failures with `netdev_err`, and restore the original value.

## Control Flow
`igc_reg_test()` first handles `IGC_STATUS` specially because it has read-only, writable, and toggling fields. It then iterates `reg_test[]` until the zero terminator, expanding entries as single registers, 0x40-spaced register arrays, 32-bit tables, or 64-bit low/high halves depending on `test_type`. Any failed comparison stores the failing register in `*data` and aborts.

`igc_eeprom_test()` initializes `*data` to zero, calls `hw->nvm.ops.validate`, and reports failure as `*data = 1`. `igc_link_test()` waits five seconds for autonegotiation, calls `igc_has_link(adapter)`, and reports failure as `*data = 1`.

## Dependencies
The file includes `igc.h` and `igc_diag.h`. It depends on `struct igc_adapter`, `struct igc_hw`, register access macros, `netdev_err`, `ARRAY_SIZE`, `ssleep`, `igc_has_link`, and initialized `hw->nvm.ops.validate`.

## Integration Points
The functions are called from `igc_ethtool.c` self-test handling. Offline tests close or reset the interface around `igc_reg_test()` and `igc_eeprom_test()`, while link testing may run online or offline. The register table uses offsets and bit masks defined by the igc register/define headers.

## Risks
Register tests are invasive because they write hardware registers. The table must avoid read-only, destructive, or live traffic-sensitive fields; running offline tests while hardware or firmware owns resources can destabilize the device. `igc_eeprom_test()` assumes `validate` is populated, which is true for detected flash in the i225 NVM setup but could be unsafe if called on a configuration where the operation pointer is absent.

## Test/Build Signals
Build coverage should catch mismatches with `struct igc_reg_test` and missing register macros. Runtime signals are `ethtool -t` results and kernel log messages identifying failed registers. Passing offline self-tests should leave original tested register values restored and should not disturb link recovery after the ethtool path reopens the interface.
