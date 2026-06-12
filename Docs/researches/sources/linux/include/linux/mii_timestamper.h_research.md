# Research: sources/linux/include/linux/mii_timestamper.h

## Purpose
This header defines a generic callback interface for MII-bus hardware timestamping devices, including PHY timestampers and external timestamping controllers.

## Important APIs/Data Structures
`struct mii_timestamper` contains callbacks for RX timestamp acceptance, TX timestamp completion, hardware timestamp ioctl set/get, link-state notification, ethtool timestamp info, and the owning `device`. `struct mii_timestamping_ctrl` provides `probe_channel` and `release_channel` operations. Registration APIs are `register_mii_tstamp_controller()`, `unregister_mii_tstamp_controller()`, `register_mii_timestamper()`, and `unregister_mii_timestamper()`.

## Control Flow
Controller drivers register a timestamp controller. PHY or net-device code resolves a timestamper for a device-tree node/port. Packet paths call RX/TX callbacks and expect accepted RX SKBs or TX timestamp requests to be completed asynchronously by the timestamper.

## Dependencies
It includes device, ethtool, sk_buff, and network timestamp headers, and forward-declares `struct phy_device`. Registration functions are compiled only with `CONFIG_NETWORK_PHY_TIMESTAMPING`; otherwise stubs return unsupported or `NULL`.

## Integration Points
The interface links PHY drivers, MAC drivers, PTP packet classification, SIOCSHWTSTAMP/SIOCGHWTSTAMP ioctls, ethtool timestamp reporting, and net timestamp completion helpers.

## Risks
Accepted RX packets must later be delivered via `netif_rx()`, so ownership mistakes leak or double-deliver SKBs. Link-state callbacks run under the PHY mutex. Disabled-config stubs must be handled by callers.

## Test/Build Signals
Build with and without `CONFIG_NETWORK_PHY_TIMESTAMPING` validates both real APIs and stubs. Runtime signals include hardware timestamp ioctl success, ethtool timestamp info, PTP RX/TX timestamp delivery, and clean unregister paths.
