# Research: sources/linux/drivers/phy/phy-can-transceiver.c

## Purpose
This driver exposes external CAN transceivers as generic PHYs. It controls transceiver standby, enable, and silent GPIOs, optionally selects a mux state while powered, and advertises a maximum link rate from the `max-bitrate` device property.

## Important APIs/Data Structures
`struct can_transceiver_data` contains feature flags describing which GPIOs or channel count apply to a compatible device. `struct can_transceiver_phy` stores a generic PHY and per-channel GPIOs. `struct can_transceiver_priv` stores an optional mux state, the channel count, and a flexible array of per-channel PHY state.

The supported compatible strings map to flag sets for TI TCAN1042, TI TCAN1043, NXP TJA1048, NXP TJA1051, NXP TJA1057, and NXP TJR1443. The generic PHY operations are `can_transceiver_phy_power_on()` and `can_transceiver_phy_power_off()`.

## Control Flow
Probe matches device data, chooses one or two channels, allocates private state, optionally acquires a mux state, reads `max-bitrate`, and then creates one generic PHY per channel. For each channel, it conditionally obtains indexed `standby`, `enable`, and `silent` GPIOs according to the compatible-specific flags and attaches private data to the PHY. Finally, it registers a custom OF xlate function.

Power-on selects the mux if present, drives silent low, standby low, and enable high. Power-off drives silent high, standby high, and enable low, then deselects the mux if present. The xlate callback returns channel zero directly for single-channel devices and uses one OF argument as the channel index for dual-channel devices.

## Dependencies
The driver depends on OF matching, platform devices, generic PHY, GPIO descriptors, optional mux consumer support, and module infrastructure. It uses `struct_size()` and a counted flexible array for channel storage.

## Integration Points
Device-tree compatible data determines GPIO requirements and channel count. CAN controller nodes can reference the PHY provider; dual-channel transceivers pass a channel index. Optional mux integration lets a board route CAN signals only while the PHY is powered. `phy->attrs.max_link_rate` communicates the optional bitrate limit to consumers.

## Risks
The driver assumes `of_match_node()` succeeds and immediately dereferences match data; this is normal for OF-matched platform drivers but fragile if instantiated another way. Optional GPIO descriptors may be NULL, which is safe for `gpiod_set_value_cansleep()` but means missing GPIOs can silently reduce hardware control. For dual-channel devices, incorrect PHY arguments can select the wrong channel or fail translation.

## Test/Build Signals
Build signals include successful compilation with generic PHY, GPIO descriptor, mux, and OF support. Runtime signals include successful PHY creation for one- and two-channel compatibles, correct xlate behavior, mux select/deselect on power transitions, GPIO level changes for each supported flag combination, and propagation of `max-bitrate` to `phy->attrs.max_link_rate`.
