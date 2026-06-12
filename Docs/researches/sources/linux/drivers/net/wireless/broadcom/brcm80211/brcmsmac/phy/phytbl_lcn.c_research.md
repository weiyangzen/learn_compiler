# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_lcn.c

## Purpose
This file provides static LCN-PHY calibration and lookup tables plus exported `phytbl_info` descriptors that tell the PHY loader which table data to write, where, and at what entry width.

## Important APIs/Data Structures
- Static RX-gain data covers revision-0, 2.4 GHz, 5 GHz, and external-LNA variants through gain, auxiliary-gain-index, gain-index, and gain-value arrays.
- `dot11lcnphytbl_rx_gain_info_*` descriptor arrays package RX-gain tables for revision and band-specific loading.
- `dot11lcnphytbl_info_rev0` describes base revision-0 tables including minimum signal square, noise scale, filter control, power-save control, gain, switch control, noise floor, spur, unsupported MCS, IQ local, and PAPD compensation data.
- `dot11lcn_sw_ctrl_tbl_info_4313*` descriptors select chip/board-specific switch-control tables for BCM4313 variants.
- `struct lcnphy_tx_gain_tbl_entry` arrays provide 128-entry TX gain tables for 2 GHz, 2 GHz external PA, and 5 GHz operation.
- Exported size constants use `ARRAY_SIZE()` for descriptor counts.

## Control Flow
There is no executable control flow beyond constant initialization. Runtime PHY code selects one of the exported descriptor arrays or TX gain arrays, then iterates the descriptors to load the referenced static table data into hardware.

## Dependencies
- Includes `<types.h>` for fixed-width aliases.
- Includes `phytbl_lcn.h`, which depends on `phy_int.h` for `struct phytbl_info` and repeats the public declarations.
- Uses `ARRAY_SIZE()` through the included PHY/kernel headers.

## Integration Points
- LCN PHY implementation includes `phytbl_lcn.h` and consumes the exported descriptors during PHY initialization, band selection, external-LNA handling, and board-specific switch-control setup.
- Descriptor fields correspond to destination table id, offset, element count, and element width expected by the PHY table-write routines.
- TX gain arrays integrate with transmit power/gain selection code that indexes `lcnphy_tx_gain_tbl_entry` records.

## Risks
- Table contents are hardware calibration constants; small value or width errors can degrade RF behavior without compile-time failures.
- The header declares `dot11lcn_sw_ctrl_tbl_info_4313_epa_combo`, but this file exports `dot11lcn_sw_ctrl_tbl_info_4313_bt_epa`; a caller using the undeclared-by-source symbol name would fail at link time.
- Descriptor widths must match backing array element widths; mismatch would cause incorrect hardware writes.
- Several RX-gain descriptor sets reuse 5 GHz data for external-LNA 5 GHz, so changes to shared arrays affect multiple configurations.

## Test/Build Signals
- Compilation checks array syntax, exported symbol declarations, and availability of `struct phytbl_info`.
- Link-time validation catches missing exported symbols if a caller references a declared but undefined descriptor.
- Meaningful runtime signals are successful LCN PHY table load, stable RX gain/noise behavior, correct switch-control state on BCM4313 variants, and sane TX gain stepping across all 128 entries.
