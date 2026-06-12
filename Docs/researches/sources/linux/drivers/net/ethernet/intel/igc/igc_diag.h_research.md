# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_diag.h

## Purpose
`igc_diag.h` declares the igc diagnostic self-test interface and the data shape used to describe register tests. It is the compact contract between diagnostic implementation and ethtool self-test orchestration.

## Important APIs/Data Structures
The header declares `igc_reg_test()`, `igc_eeprom_test()`, and `igc_link_test()`. It defines `struct igc_reg_test` with `reg`, `array_len`, `test_type`, `mask`, and `write` fields, allowing diagnostics to represent register offsets, repeated layouts, and masked write/read expectations.

It also defines test-type constants: `PATTERN_TEST`, `SET_READ_TEST`, `TABLE32_TEST`, `TABLE64_TEST_LO`, and `TABLE64_TEST_HI`.

## Control Flow
There is no executable control flow. The comments define how `igc_diag.c` interprets the table: normal registers may be single entries or 0x40-spaced arrays, while table tests are treated specially as contiguous 32-bit entries or low/high halves of 64-bit entries.

## Dependencies
This header assumes `struct igc_adapter`, `u64`, `u16`, `u8`, and `u32` are visible to includers through existing igc/Linux includes. It does not include guards or direct Linux type includes in this snapshot, so its safe use depends on inclusion after broader driver headers.

## Integration Points
`igc_diag.c` includes this header to define its static register table and exported test functions. `igc_ethtool.c` includes it to run diagnostics from the ethtool `.self_test` operation.

## Risks
The lack of an include guard is acceptable only if the local include pattern avoids repeated inclusion problems. Changes to test-type numeric values must stay synchronized with the switch in `igc_reg_test()`. Adding new table modes requires updating both the header and implementation.

## Test/Build Signals
Compiler errors in `igc_diag.c` or `igc_ethtool.c` are the main build signal. Runtime signal comes from ethtool self-tests invoking the declared functions and seeing consistent test indexes and result semantics.
