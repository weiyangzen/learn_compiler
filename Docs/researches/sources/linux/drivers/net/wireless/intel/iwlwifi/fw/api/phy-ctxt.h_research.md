# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/phy-ctxt.h

## Purpose

This header defines firmware PHY context configuration structures and channel encoding constants. PHY contexts describe band, channel width, control-channel position, link to an LMAC, RX-chain policy, SBB bandwidth, puncturing, and DSP flags.

## Important APIs/Data Structures

- Band constants are `PHY_BAND_5`, `PHY_BAND_24`, and `PHY_BAND_6`.
- Channel width constants cover 20/40/80/160/320 MHz via `IWL_PHY_CHANNEL_MODE*`.
- Control-position constants and comments define how legacy, VHT, and EHT control-channel offsets are encoded.
- `iwl_fw_channel_info_v1` and current `iwl_fw_channel_info` describe channel number, band, width, and control position.
- RX chain bitfield masks define force/valid/selection/count/MIMO fields for `rxchain_info`.
- `NUM_PHY_CTX` is currently 3.
- `iwl_phy_context_cmd_v1` and current `iwl_phy_context_cmd` are versioned PHY context commands; current versions add `lmac_id`, SBB/puncture fields, secondary control-channel location, and reserved alignment.

## Control Flow

The driver creates or modifies a PHY context by filling context ID/color, action, channel information, LMAC assignment, RX chain or SBB fields, and DSP flags. Older firmware uses the v1 tail structure with apply time and TX parameter color; newer firmware uses the current layout with version-specific interpretation of the union.

## Dependencies

This header relies on kernel fixed-width/endian types and command action definitions from the broader firmware API. Channel definitions here are consumed by MAC/link/location code when selecting band, width, and control-channel position.

## Integration Points

PHY contexts connect MAC/link configuration to actual radio resources. The link configuration API references PHY IDs, while location and channel-switch paths depend on compatible band/channel-width/control-position encoding. Puncture-mask fields integrate with EHT channel operation.

## Risks

The control-channel encoding is compact and width-dependent, making off-by-one or wrong-side errors easy. `NUM_PHY_CTX` has a TODO noting it may need runtime firmware awareness. The union field changes meaning across command versions, so firmware version selection must be exact. Several fields are poorly documented in-source, especially chain and DSP details.

## Test/Build Signals

Build checks include successful users of channel and PHY context structs. Runtime validation includes firmware accepting PHY context commands, expected channel tuning, correct 6 GHz/320 MHz handling, correct puncturing behavior, and no firmware assert during link activation.
