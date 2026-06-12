# Research: sources/linux/drivers/net/wireless/realtek/rtw88/phy.h

## Purpose

This header declares the shared rtw88 PHY interface. It exposes rate-section arrays, PHY/RF/table/TX-power/power-tracking APIs, table declaration macros, RFE selection helpers, DIG helpers, TX power parameter structures, CCK packet-detection levels, and common bit masks used by PHY and chip-specific table code.

## Important APIs/Data Structures

- Extern rate data: CCK, OFDM, HT 1-4 stream, VHT 1-4 stream arrays, `rtw_rate_section`, and `rtw_rate_size`.
- PHY lifecycle and dynamic APIs: `rtw_phy_init`, `rtw_phy_dynamic_mechanism`, `rtw_phy_set_edcca_th`, `rtw_phy_adaptivity_set_mode`, `rtw_phy_parsing_cfo`, and `rtw_phy_tx_path_diversity`.
- RF APIs: direct and SIPI read/write functions plus mixed write selection.
- Table APIs: `rtw_phy_setup_phy_cond`, `rtw_parse_tbl_phy_cond`, `rtw_parse_tbl_bb_pg`, `rtw_parse_tbl_txpwr_lmt`, `rtw_phy_cfg_mac`, `rtw_phy_cfg_agc`, `rtw_phy_cfg_bb`, `rtw_phy_cfg_rf`, and table declaration macros.
- TX power structures and APIs: `struct rtw_txpwr_lmt_cfg_pair`, `struct rtw_phy_pg_cfg_pair`, `struct rtw_power_params`, `rtw_phy_init_tx_power`, `rtw_phy_get_tx_power_index`, `rtw_get_tx_power_params`, and `rtw_phy_set_tx_power_level`.
- RFE helpers: `rtw_get_rfe_def()` and `rtw_check_supported_rfe()` select efuse-indexed front-end definitions and validate required power tables.

## Control Flow

- The header establishes table-driven control flow through macros. `RTW_DECL_TABLE_PHY_COND*` creates `struct rtw_table` objects using `rtw_parse_tbl_phy_cond`, while `RTW_DECL_TABLE_RF_RADIO`, `RTW_DECL_TABLE_BB_PG`, and `RTW_DECL_TABLE_TXPWR_LMT` bind RF, power-by-rate, and power-limit tables to the correct parsers.
- `rtw_get_rfe_def()` reads the chip RFE table size and efuse RFE option, then returns the selected RFE definition or `NULL`.
- `rtw_check_supported_rfe()` uses that selection to require at least PHY power-group and TX power-limit tables before board setup proceeds.
- Function declarations here are implemented mostly in `phy.c` but are used by core, chip, and table modules during initialization, watchdog, RX processing, and channel changes.

## Dependencies

- Includes `debug.h` and relies on core types from `main.h` being visible before or through include order.
- Uses `struct rtw_dev`, `struct rtw_table`, `struct rtw_hal`, `struct rtw_swing_table`, `enum rtw_rf_path`, `enum rtw_bandwidth`, and rate constants defined by the core header.
- Table declaration macros depend on chip data arrays being named consistently with the macro argument.

## Integration Points

- Chip-specific table files use the declaration macros to publish MAC/BB/AGC/RF/BB-PG/TX-power-limit tables in the common format.
- Core setup calls `rtw_check_supported_rfe()` and PHY initialization/TX power functions through this header.
- Chip calibration and power-tracking code calls swing-table and thermal helper APIs.
- RX status parsing and dynamic mechanisms use the public CFO, DIG, and path-diversity declarations.

## Risks

- Macro-generated table objects encode parser and callback choices. A wrong macro on a table can make valid data be interpreted as a different layout.
- `rtw_get_rfe_def()` returns `NULL` for out-of-range efuse options; callers must check or use `rtw_check_supported_rfe()`.
- Duplicated mask definitions such as `RFREG_MASK` mirror core constants; divergence would make RF access inconsistent.
- Table pair structures are compact hardware-data contracts; field reordering would break all generated chip tables.
- `rtw_power_params` carries signed and unsigned components; consumers must preserve signedness when combining offsets and limits.

## Test/Build Signals

- Build signal: chip table modules depending on the macros will fail if parser prototypes or table object initializers drift.
- Probe signal: supported RFE detection and table load are the main runtime checks for the helper contracts.
- Runtime signal: successful channel changes and watchdog PHY updates indicate the declared APIs match their implementations.
- Failure signal: unsupported RFE logs, invalid table parsing warnings from `phy.c`, or RF path errors often trace to wrong table declarations or RFE selection through this header.
