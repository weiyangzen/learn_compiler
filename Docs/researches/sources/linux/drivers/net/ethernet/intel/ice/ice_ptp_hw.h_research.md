# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_ptp_hw.h

## Purpose

This header defines the public and internal contract for ice PTP hardware support. It declares timer command enums, PHY/link/FEC classifications, CGU pin descriptors, calibration data structures, exported PTP/CGU APIs, and many register constants used by the implementation in `ice_ptp_hw.c`.

## Important APIs/Data Structures

- `enum ice_ptp_tmr_cmd` names the source/PHY timer operations: initialize time, initialize increment value, adjust time, adjust at time, read time, and no-op.
- `enum ice_ptp_serdes`, `enum ice_ptp_link_spd`, `enum ice_ptp_fec_mode`, and `enum ice_eth56g_link_spd` classify link modes used by timestamp offset and calibration code.
- `enum eth56g_res_type` and `struct ice_phy_reg_info_eth56g` describe ETH56G PHY resource spaces and their base/step addressing model.
- `struct ice_time_ref_info_e82x` and `struct ice_vernier_info_e82x` provide PLL frequency, nominal increment, and Vernier calibration constants for E82x hardware.
- `struct ice_eth56g_mac_reg_cfg` captures ETH56G MAC timestamp configuration values, including Tx/Rx modes, strobe delays, block/marker timing, and fixed-point offsets.
- `struct ice_cgu_pin_desc` describes DPLL/CGU pins by name, hardware index, pin type, and supported frequencies.
- Exported functions include generic PTP operations, E82x quad and Vernier helpers, E810 SMA/CGU helpers, and ETH56G-specific timer, interrupt, one-step, and soft-reset helpers.

## Control Flow

- Callers include this header to use generic APIs first, such as `ice_ptp_init_hw`, `ice_ptp_init_phc`, `ice_ptp_init_time`, `ice_ptp_write_incval`, and `ice_ptp_adj_clock`.
- Family-specific APIs are exposed when upper layers need a hardware-specific operation, such as E82x Tx/Rx offset programming or ETH56G one-step configuration.
- Inline helpers such as `ice_e82x_time_ref`, `ice_set_e82x_time_ref`, `ice_e82x_pll_freq`, and `ice_e82x_nominal_incval` connect hardware capabilities to calibration tables.
- `ice_get_base_incval` selects the nominal source timer increment from `hw->mac_type`, returning E810/E830, E82x, or ETH56G defaults.
- The remainder of the header supplies register offsets, masks, and command encodings consumed by the implementation during PHY timer setup, timestamp memory access, and CGU/SMA control.

## Dependencies

- The header includes `<linux/dpll.h>` for DPLL pin and lock-state types used by CGU helper declarations.
- It relies on ice-wide types and macros visible to includers, including `struct ice_hw`, `enum ice_mac_type`, `enum ice_tspll_freq`, `NUM_ICE_TSPLL_FREQ`, `ICE_M`, `GENMASK`, `BIT`, and register macros.
- External constant tables `eth56g_phy_res`, `e82x_time_ref`, `e822_vernier`, and `eth56g_mac_cfg` are declared here and defined elsewhere in the PTP constants implementation.
- Several declarations use Linux fixed-width and endian-aware types such as `u8`, `u16`, `u32`, `u64`, `s32`, `__le16`, and `uint`.

## Integration Points

- `ice_ptp_hw.c` is the primary implementation consumer, but broader ice PTP, DPLL, SyncE, and representor-independent networking code can call the exported declarations.
- Device capability fields in `struct ice_hw` drive many inline choices, especially `hw->func_caps.ts_func_info.time_ref` and timer index ownership/association.
- Linux DPLL exposure depends on `struct ice_cgu_pin_desc` and functions that return pin names, types, frequencies, recovered-clock ranges, and output state capabilities.
- Sideband and PHY register constants align with `ice_sbq_cmd.h` and lower-level admin queue access to program PHY devices not reachable through direct MMIO.

## Risks

- This header mixes public declarations with a large set of low-level register definitions. Changes can silently affect many implementation paths because macros encode hardware register layout.
- Enums with `NUM_*` sentinels must remain synchronized with calibration and configuration tables. Adding a link speed or resource type without updating tables risks out-of-bounds access or incorrect configuration.
- `ice_get_base_incval` returns zero for unsupported MAC types, so callers must not treat every device as PTP-capable without checking support.
- Duplicate C827 handle defines appear in the header. They currently match, but repeated constants increase maintenance risk if one copy changes.
- Fixed-point masks and split-register constants must match hardware documentation exactly; small bitfield mistakes can create systematic timestamp offsets.

## Test/Build Signals

- Build signal: this header must compile for all users of the ice driver without incomplete types or missing macros, especially when DPLL support headers are available.
- Table consistency signal: `NUM_ICE_PTP_LNK_SPD`, `NUM_ICE_ETH56G_LNK_SPD`, `NUM_ETH56G_PHY_RES`, and `NUM_ICE_TSPLL_FREQ` should match the sizes of the corresponding external constant tables.
- Runtime signal: supported devices should receive nonzero nominal increments from `ice_get_base_incval`.
- DPLL signal: CGU helpers declared here should successfully expose pin metadata for supported E810/E823/E825 boards.
- Hardware signal: PTP timer commands and register masks defined here are indirectly validated by successful PHC initialization, frequency adjustment, and Tx timestamp read/clear loops.
