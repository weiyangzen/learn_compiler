# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_ptp_consts.h

## Purpose

`ice_ptp_consts.h` provides static hardware constants used by the ICE PTP hardware layer. It is data-oriented rather than control-oriented: it maps PHY resources, MAC timestamp configuration values, reference-clock parameters, and Vernier calibration parameters to device families, link speeds, FEC modes, and clock sources.

The constants support precise timestamp generation and correction. They encode register base addresses, register stride values, block timing, marker timing, Tx/Rx fixed offsets, FEC-specific offsets, one-step offsets, PLL frequencies, nominal increment values, and E822 Vernier conversion clocks.

## Important APIs and Data Structures

`eth56g_phy_res` is an array of `struct ice_phy_reg_info_eth56g` indexed by ETH56G PHY resource identifiers. It provides base address and step values for PTP registers, PTP memory, XPCS registers, MAC registers, and GPCS registers.

`eth56g_mac_cfg` is an array of `struct ice_eth56g_mac_reg_cfg` indexed by ETH56G link speed. Each entry describes Tx/Rx mode programming, marker and codeword delays, block timing, optional marker timing, and Tx/Rx offsets for SerDes, no-FEC, FC-FEC, RS-FEC, SFD, bitslip/deskew, and one-step timestamp paths.

`e82x_time_ref` is an array of `struct ice_time_ref_info_e82x` indexed by timestamp PLL reference frequency. It maps each supported reference source to a PLL frequency and nominal PHC increment value.

`e822_vernier` is an array of `struct ice_vernier_info_e82x` indexed by PTP link speed. It gives E822 Vernier calibration code the parallel clock, PCS clock, Reed-Solomon gearbox or deskew clock values, fixed Tx/Rx delays, and PMD adjustment divisor needed to program conversion ratios and timestamp offsets.

The header does not declare functions. Its exported surface is these const arrays, guarded by `_ICE_PTP_CONSTS_H_`.

## Control Flow

There is no runtime control flow in this file. Its data is consumed by helper functions elsewhere, primarily the PTP hardware layer included through `ice_ptp_hw.h` and called by `ice_ptp.c`.

The implied flow is lookup-based. Hardware initialization or link reconfiguration selects a device family and link-speed index, reads the appropriate array entry, then writes PHY/MAC registers or computes correction values from the constants.

For ETH56G devices, code can select an `eth56g_phy_res` entry to compute resource-local register addresses and an `eth56g_mac_cfg` entry to configure timestamp modes and delay offsets for the active speed and FEC mode.

For E82x/E822 devices, code can select `e82x_time_ref` based on the current TSPLL frequency to program nominal clock increment behavior, and select `e822_vernier` based on link speed to configure Vernier calibration ratios and fixed delays.

## Dependencies

The file depends on type definitions and enum constants from ICE PTP hardware headers, including `struct ice_phy_reg_info_eth56g`, `struct ice_eth56g_mac_reg_cfg`, `struct ice_time_ref_info_e82x`, `struct ice_vernier_info_e82x`, `NUM_ETH56G_PHY_RES`, `NUM_ICE_ETH56G_LNK_SPD`, `NUM_ICE_TSPLL_FREQ`, and `NUM_ICE_PTP_LNK_SPD`.

It also depends on enum indexes such as `ETH56G_PHY_REG_PTP`, `ETH56G_PHY_MEM_PTP`, `ETH56G_PHY_REG_XPCS`, `ETH56G_PHY_REG_MAC`, `ETH56G_PHY_REG_GPCS`, ETH56G link-speed constants, TSPLL frequency constants, and E822 PTP link-speed constants.

No Linux runtime APIs are used directly here. The values are pure compile-time data but must match the hardware programming formulas used by the consuming code.

## Integration Points

The constants integrate with PHY and MAC timestamp programming paths. `ice_ptp.c` calls high-level helpers such as `ice_start_phy_timer_eth56g`, `ice_start_phy_timer_e82x`, `ice_phy_cfg_tx_offset_e82x`, `ice_phy_cfg_rx_offset_e82x`, `ice_ptp_write_incval`, and `ice_get_base_incval`; those helpers are the likely consumers of this file's tables.

`eth56g_phy_res` supports address calculation for ETH56G PTP, XPCS, MAC, and GPCS register spaces. `eth56g_mac_cfg` supports timestamp mode and offset configuration when an E825C or other ETH56G-based device changes link speed or FEC mode.

`e82x_time_ref` integrates with PHC initialization and frequency adjustment by providing nominal increment values for different reference clocks. `e822_vernier` integrates with link-up calibration and offset-validity flows for E822/E823-style Vernier timestamping.

Because the arrays are keyed by enum values, integration correctness depends on enum order and array length staying synchronized with the consuming hardware code.

## Risks

The main risk is silent precision failure. Wrong constants can compile cleanly but produce timestamp offsets, frequency drift, or invalid calibration that only appears in hardware PTP accuracy testing.

Array index drift is a risk. If a new link speed, PHY resource, TSPLL frequency, or PTP speed enum is added without updating these tables, consumers may read zero-initialized or mismatched data.

Several fields use zero to mean unused, especially in Vernier conversion clock entries. Consuming code must distinguish intentional unused values from missing data.

Negative offsets are represented as unsigned hexadecimal two's-complement-style values in many ETH56G entries. Consumers must interpret signed fields correctly according to the struct definitions and register programming format.

Comments document human-readable timing values alongside fixed-point or register-encoded constants. If code or comments are updated independently, reviewers may trust stale comments and miss a data error.

The file defines const data in a header. If included by multiple C translation units without appropriate build assumptions, this can create multiple definitions. In this driver layout it is likely included in a controlled hardware implementation unit, but any new include site should be reviewed carefully.

## Test and Build Signals

Build coverage should verify that every designated initializer index exists and that all array sizes match their `NUM_*` constants. Adding enum entries should produce review pressure even if compilation still succeeds.

Hardware validation should measure PHC frequency stability for every supported `e82x_time_ref` source and timestamp accuracy across every populated ETH56G and E822 link-speed/FEC combination.

Link reconfiguration tests are important because these constants are selected when speed or FEC mode changes. Tests should exercise 1G, 2.5G, 10G, 25G, 40G, 50G, and 100G variants where supported, including RS-FEC and FC-FEC cases.

PTP validation should include one-step Tx timestamping, two-step Tx timestamping, Rx timestamping, link flap recalibration, reset/rebuild restoration, and comparison against an external time reference.

Static review signals include nonzero offsets for required modes, intentional zeroes only in documented unused fields, no missing designated speed entries, and consistency between fixed-delay values and the consuming conversion formulas.
