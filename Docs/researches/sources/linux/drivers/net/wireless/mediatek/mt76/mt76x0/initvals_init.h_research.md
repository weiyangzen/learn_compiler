# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x0/initvals_init.h

## Purpose
This header contains static MAC, BBP, and DCOC register initialization tables used during MT76x0 hardware bring-up.

## Important APIs/data structures
The important arrays are `common_mac_reg_table[]`, `mt76x0_mac_reg_table[]`, `mt76x0_bbp_init_tab[]`, and `mt76x0_dcoc_tab[]`. Each is an array of `struct mt76_reg_pair`, pairing a register address with an initialization value.

## Control flow
The header does not execute code. `init.c` writes these arrays through the `RANDOM_WRITE` macro. MAC tables are written in `mt76x0_init_mac_registers()`. BBP and DCOC tables are written in `mt76x0_init_bbp()` after BBP readiness is confirmed.

## Dependencies
It depends on mt76 register definitions and `struct mt76_reg_pair`. It is included by `init.c`, which supplies the register write mechanism and ordering.

## Integration points
These tables are part of the common hardware initialization path invoked by both USB and PCIe MT76x0 variants. Their values configure MAC timing, aggregation, queue, BBP, and calibration-related defaults before EEPROM-driven PHY setup runs.

## Risks
The table values are opaque hardware constants. A wrong value can cause subtle runtime symptoms such as poor throughput, bad RX filtering, broken aggregation, calibration drift, or failed MAC/BBP startup. Because writes are bulk-applied, table ordering can matter when registers have side effects.

## Test/build signals
Compilation only checks that registers are defined. Runtime validation should focus on successful probe, no BBP readiness errors, stable packet TX/RX, expected aggregation behavior, and no calibration failures after initialization.
