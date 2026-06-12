# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9485_initvals.h

## Purpose

`ar9485_initvals.h` supplies AR9485 1.1 initialization tables for the ath9k AR9003 path. It contains core MAC/baseband/radio/SOC tables, RX gain tables, multiple TX gain profiles including green and spur variants, a small pre-baseband table, mode-specific postambles, and PCIe PHY low-power clock-request tables.

## Important APIs/Data Structures

- Header guard: `INITVALS_9485_H`.
- Alias macros:
  - `ar9485_modes_lowest_ob_db_tx_gain_1_1` maps to `ar9485Modes_low_ob_db_tx_gain_1_1`.
  - `ar9485_1_1_mac_postamble` reuses `ar9331_1p1_mac_postamble`.
  - `ar9485_1_1_baseband_core_txfir_coeff_japan_2484` reuses the AR9300 2.2 Japan FIR table.
- Core and gain arrays:
  - `ar9485_1_1_mac_core[][2]`, `ar9485_1_1_baseband_core[][2]`, `ar9485_1_1_radio_core[][2]`, `ar9485_1_1_soc_preamble[][2]`, `ar9485_1_1_radio_postamble[][2]`, and `ar9485_1_1[][2]`.
  - RX gain tables `ar9485_common_rx_gain_1_1` and `ar9485Common_wo_xlna_rx_gain_1_1`.
  - TX gain families `ar9485Modes_high_power_tx_gain_1_1`, `ar9485Modes_green_ob_db_tx_gain_1_1`, `ar9485Modes_high_ob_db_tx_gain_1_1`, `ar9485Modes_low_ob_db_tx_gain_1_1`, and `ar9485Modes_green_spur_ob_db_tx_gain_1_1`.
  - `ar9485_1_1_baseband_postamble[][5]` supplies per-mode BB postamble values.
  - PCIe arrays `ar9485_1_1_pcie_phy_clkreq_disable_L1` and `ar9485_1_1_pll_on_cdr_on_clkreq_disable_L1`.

## Control Flow

The header contains no functions. External AR9485 revision setup loads the arrays into init descriptors. Reset/programming code writes the small pre-baseband table, core arrays, mode-specific postambles, selected RX/TX gain tables, Japan FIR table when needed, and one of the PCIe PHY tables depending on bus configuration. The register order inside each array is the only local sequencing mechanism.

## Dependencies

- Requires `u32` from the surrounding kernel/ath9k environment.
- Depends on AR9331 1.1 for the aliased MAC postamble and AR9300 2.2 for Japan FIR data.
- Depends on AR9003 init code for table selection, mode-column selection, PCIe table selection, and gain policy.
- Array dimensions must match `INIT_INI_ARRAY` and `REG_WRITE_ARRAY` expectations.

## Integration Points

- `ar9485_1_1` integrates as a pre/baseband preliminary table.
- MAC, BB, radio, and SOC arrays populate split init descriptors for AR9485 1.1.
- `ar9485_common_rx_gain_1_1` and `ar9485Common_wo_xlna_rx_gain_1_1` integrate with RX gain selection.
- The five TX gain families integrate with OB/DB, high-power, green, and green-spur gain policy branches.
- PCIe tables integrate with SerDes and low-power clock-request configuration.
- The Japan FIR alias integrates with channel 2484 MHz programming.

## Risks

- TX gain table choice affects transmit power, thermal behavior, and regulatory compliance; green and spur variants must remain tied to the correct policy paths.
- `ar9485_1_1_radio_postamble` is a two-column table unlike many radio postambles in adjacent headers; changing its shape would break consumers.
- Aliasing the lowest gain table to the low gain table may be intentional silicon guidance; splitting it without validation risks behavior changes.
- PCIe PHY constants may affect link stability and power saving and require suspend/resume or bus-level testing.

## Test/Build Signals

- Build signal: the header compiles through the AR9003 hardware include path with all alias targets defined.
- Static signal: all table row widths remain consistent, especially the `[2]` radio postamble and PCIe arrays versus `[5]` mode-specific gain/postamble arrays.
- Runtime signal: AR9485 1.1 devices should complete reset/calibration, associate in supported bands, use selected RX/TX gain profiles correctly, and maintain PCIe stability through low-power transitions.
