# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_link.h

## Purpose

`bnx2x_link.h` defines the public link-management contract for the Broadcom/QLogic `bnx2x` Ethernet driver. It describes the data exchanged between the driver core and the link control code, the per-PHY callback table used to abstract different internal and external PHY devices, constants for media, loopback, flow control, EEPROM, EEE, LED, DCBX/PFC/ETS behavior, and the function prototypes used to initialize, reset, update, probe, and periodically service link state.

The file is declarative rather than executable. Its main role is to keep link configuration inputs, link status outputs, PHY-specific operations, and traffic-class configuration structures synchronized between the C implementation and driver callers.

## Important APIs and Data Structures

The central data structures are `struct bnx2x_phy`, `struct link_params`, and `struct link_vars`.

`struct bnx2x_phy` models one physical link endpoint. It stores the PHY type, MDIO address, default MDIO device address, flags, RX/TX preemphasis arrays, MDIO controller base, supported capabilities, media type, firmware-version register address, requested speed/duplex/flow-control settings, speed capability mask, and a table of PHY-specific callbacks. The callback typedefs include `config_init_t`, `read_status_t`, `link_reset_t`, `config_loopback_t`, `format_fw_ver_t`, `hw_reset_t`, `set_link_led_t`, and `phy_specific_func_t`. The callback table is the main polymorphic API: common link code can configure and query a PHY without hard-coding each PHY implementation into the caller.

`struct link_params` is the input/configuration block passed into link operations. It carries the port number, loopback mode, MAC address, requested duplex/flow control/speed arrays indexed by `LINK_CONFIG_IDX`, shared-memory bases, speed capability masks, switch and lane configuration, chip ID, feature flags, discovered PHY array, EEE mode, LED mode, multi-PHY configuration, the parent `struct bnx2x *bp`, link flags, LFA base, and link attribute synchronization state.

`struct link_vars` is the output/state block maintained by link operations. It records PHY flags, selected MAC type, internal PHY link indication, aggregate link-up state, resolved line speed, duplex, flow control, IEEE flow control, shared-memory link status, EEE status, fault detection, KR2 recovery counter, periodic flags, AEU interrupt mask, ASIC reset state, and Warpcore runtime transition state.

Other important structures include `struct bnx2x_reg_set` for a simple MDIO register write tuple, `struct bnx2x_nig_brb_pfc_port_params` for pause/PFC programming across NIG and BRB resources, and the ETS model composed of `struct bnx2x_ets_params`, `struct bnx2x_ets_cos_params`, `struct bnx2x_ets_bw_params`, `struct bnx2x_ets_sp_params`, and `enum bnx2x_cos_state`.

Important function prototypes include:

- `bnx2x_phy_init`, `bnx2x_link_reset`, `bnx2x_lfa_reset`, and `bnx2x_link_update` for the main link lifecycle.
- `bnx2x_phy_read` and `bnx2x_phy_write` for MDIO access.
- `bnx2x_link_status_update`, `bnx2x_test_link`, and `bnx2x_get_ext_phy_fw_version` for status and version reporting.
- `bnx2x_set_led`, `bnx2x_handle_module_detect_int`, `bnx2x_init_mod_abs_int`, and `bnx2x_period_func` for hardware indications and asynchronous/periodic link events.
- `bnx2x_common_init_phy`, `bnx2x_ext_phy_hw_reset`, `bnx2x_sfx7101_sp_sw_reset`, `bnx2x_hw_reset_phy`, `bnx2x_phy_selection`, `bnx2x_phy_probe`, and `bnx2x_fan_failure_det_req` for PHY discovery and reset paths.
- `bnx2x_read_sfp_module_eeprom` for SFP/SFP+ EEPROM reads.
- `bnx2x_set_rx_filter`, `bnx2x_update_pfc`, `bnx2x_ets_disabled`, `bnx2x_ets_bw_limit`, `bnx2x_ets_strict`, and `bnx2x_ets_e3b0_config` for data-path gating and DCBX traffic-class programming.

## Control Flow

The header implies a link-control lifecycle centered on `link_params` inputs and `link_vars` outputs. Common initialization calls `bnx2x_common_init_phy` and/or `bnx2x_phy_probe` to populate the `params->phy` array and `params->num_phys`. Link bring-up then passes `link_params` and `link_vars` to `bnx2x_phy_init`, which can invoke each `bnx2x_phy` callback to initialize internal and external PHYs, set speed negotiation, configure flow control, and prepare interrupts.

Runtime link changes are handled through interrupt and polling style entry points. `bnx2x_link_update` is documented as the function to call on a link interrupt, while `bnx2x_handle_module_detect_int` handles module-detection interrupts and `bnx2x_period_func` handles periodic work. The `read_status` PHY callback updates link state for a specific PHY, and `bnx2x_link_status_update` converts shared-memory link status into the generic `link_vars` state.

Shutdown or reconfiguration flows use `bnx2x_link_reset`, `bnx2x_lfa_reset`, `bnx2x_hw_reset_phy`, external PHY reset helpers, and optional per-PHY `link_reset` or `hw_reset` callbacks. LED and loopback control are separated through `bnx2x_set_led` and the `config_loopback`/`set_link_led` callbacks. DCBX/PFC/ETS changes are modeled as separate update paths that can be applied after link is already up.

## Dependencies

This header depends on Linux kernel integer types such as `u8`, `u16`, and `u32`, and on the driver-private `struct bnx2x` type, which is only forward-referenced here through pointers. It also depends on many port hardware and shared-memory constants that are expected to be provided before or alongside this header, such as `PORT_FEATURE_FLOW_CONTROL_*`, `PORT_HW_CFG_XGXS_EXT_PHY_*`, `PORT_HW_CFG_SERDES_EXT_PHY_TYPE_MASK`, and `PORT_FEATURE_CON_SWITCH_*`.

The macros encode hardware-facing contracts: default PHY addresses, MDIO firmware parameter packing, SFP EEPROM offsets, media identifiers, loopback modes, MAC types, PHY flags, feature flags, EEE mode bits, LED modes, and DCBX COS limits. The SFP EEPROM constants assume the standard A0/A2 I2C device-address layout and fixed offsets for vendor, serial, diagnostic, and checksum fields.

Because the file is a header, its declarations must match the implementation units that define these functions and fill `struct bnx2x_phy`. Any translation unit including this file must already have the needed type and hardware macro definitions in scope.

## Integration Points

The primary integration point is the rest of the `bnx2x` driver, which passes `struct link_params` and `struct link_vars` between device initialization, interrupt handling, netdev open/close paths, PHY probing, module detection, LED control, and DCBX configuration. The embedded `struct bnx2x *bp` pointer in `link_params` ties link operations back to the parent adapter state.

Hardware integration happens through MDIO, GPIO, shared memory, NIG/BRB receive gating, MAC blocks, external PHYs, SFP EEPROM I2C access, and link/fault interrupt masks. The `MAX_PHYS`, `INT_PHY`, `EXT_PHY1`, and `EXT_PHY2` constants define how boards with direct media, single external PHY, or dual external PHY configurations are represented. `LINK_CONFIG_IDX` is an important integration convention because internal PHY and first external PHY share one request configuration slot while the second external PHY uses the other.

DCBX integration is exposed through PFC and ETS configuration objects. The COS limit macros distinguish E2/E3 and E3B0 port capabilities and feed fixed-size arrays used by the PFC and ETS APIs.

## Risks

The largest structural risk is that this header encodes hardware ABI assumptions through constants, bit masks, fixed array sizes, and packed fields. A mismatch with firmware, shared memory, board configuration, or the implementation file can produce incorrect PHY probing, wrong MDIO target selection, link state misreporting, or invalid traffic-class programming.

Indexing is another risk. `params->phy` is sized by `MAX_PHYS`, while request arrays are sized by `LINK_CONFIG_SIZE`. Callers must use `LINK_CONFIG_IDX` consistently because `INT_PHY` and `EXT_PHY1` intentionally map to the same configuration index. Direct indexing by PHY index into request arrays would be wrong for `EXT_PHY2` and out of bounds for `MAX_PHYS`.

Feature and flag fields are dense bitmaps. Incorrect flag combinations could change initialization order, disable safety checks, alter MDIO workarounds, mark an SFP module unapproved, or enable EEE/PFC behavior unexpectedly. The EEE mode field is especially compact because high bits select enable/advertise behavior while lower bits carry timer or NVRAM selector data.

Callback pointers in `struct bnx2x_phy` must be populated before use. Since the common code likely dispatches through them, missing or incompatible callbacks can cause null dereferences or silently incomplete link setup depending on how the implementation guards calls.

## Test and Build Signals

Useful build signals for this header are compile-time failures in `bnx2x` translation units caused by changed prototypes, missing hardware constants, incomplete `struct bnx2x_phy` initializers, or type mismatches in callback implementations. Because the header declares externally visible driver functions, warnings about incompatible pointer types or missing declarations are strong indicators of integration drift.

Runtime validation should focus on link lifecycle coverage: PHY probing, link up/down transitions, auto-negotiation, forced speeds including `SPEED_20000`, loopback modes, LED modes, SFP module insertion/removal, EEPROM reads from A0/A2 pages, external PHY reset paths, EEE negotiation, PFC updates while link is up, ETS disable/BW/strict modes, and multi-PHY board selection. Fault-oriented tests should include over-current, SFP TX fault, fan-failure requirement detection, KR2 recovery counter behavior, and module-not-approved handling.

This header alone has no standalone build target or executable tests. The practical signal is successful compilation of the driver and hardware or emulation testing of the link-management paths that consume these declarations.
