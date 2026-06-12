# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8814a_table.h

## Purpose

This header is the public table contract for the RTL8814A rtw88 chip support. It does not contain table payloads itself; it declares the MAC, baseband, AGC, RF, power-limit, power-tracking, and power-sequence objects consumed by the RTL8814A chip descriptor and by bus-specific modules such as the PCIe and USB wrappers.

## Important APIs/Data Structures

- `struct rtw_table` declarations cover the MAC table, AGC table, baseband table, baseband power-group tables for multiple board or RFE types, four RF-path tables, and transmit-power-limit tables.
- `struct rtw_pwr_track_tbl` declarations provide thermal power tracking tables for default and several type-specific variants.
- `card_disable_flow_8814a` and `card_enable_flow_8814a` declare arrays of `struct rtw_pwr_seq_cmd` pointers used by core power sequencing.
- The file is an include-guarded declaration layer, so all declared symbols must be defined by companion RTL8814A table implementation files linked into the same driver configuration.

## Control Flow

There is no executable control flow in this header. Runtime flow is indirect: the chip descriptor references these symbols, the rtw88 common PHY loader applies `struct rtw_table` objects during device initialization, and power-management code walks the `card_enable_flow_8814a`/`card_disable_flow_8814a` sequences during state transitions.

## Dependencies

The declarations depend on rtw88 core type definitions for `struct rtw_table`, `struct rtw_pwr_track_tbl`, and `struct rtw_pwr_seq_cmd`. This header intentionally omits includes for those types, relying on include order from chip implementation files such as `rtw8814a.h`/`main.h`/`phy.h` in the surrounding driver.

## Integration Points

The key integration point is `rtw8814a_hw_spec`, referenced by the PCIe and USB bus wrappers, which is expected to select these tables through its RFE definitions and chip configuration. The separate per-type declarations allow the same chip support to choose alternate power-group, transmit-limit, and thermal-tracking data for different board modules.

## Risks

- Since this file only declares external data, any mismatch between declarations and definitions will surface as link failures or, worse, wrong table selection if symbols are wired incorrectly in the chip descriptor.
- RTL8814A has four RF paths and many board-type table variants; incomplete pairing between RFE type and table declaration can produce calibration or regulatory transmit-power errors.
- The header depends on external type visibility instead of self-contained includes, so include-order changes can cause compile failures.

## Test/Build Signals

Useful build signals are successful compilation and linking of RTL8814A modules, especially configurations that include both `rtw8814ae` and `rtw8814au`. Runtime signals include successful MAC/BB/RF table loading, clean power-on and power-off transitions through the declared flows, and absence of transmit-power-limit or power-tracking table lookup warnings.
