# Research: sources/linux/include/linux/net_tstamp.h

## Purpose
This header defines kernel-side helpers and structures for network timestamping configuration. It extends the UAPI hardware timestamping config with source/provider metadata used by netdev and PHY timestamp providers.

## Important APIs/Data Structures
- `SOF_TIMESTAMPING_SOFTWARE_MASK` and `SOF_TIMESTAMPING_HARDWARE_MASK` group software and hardware timestamping flags.
- `struct hwtstamp_provider_desc` identifies a timestamp provider by index and qualifier.
- `struct hwtstamp_provider` stores RCU cleanup state, source type, optional PHY device, and provider description.
- `struct kernel_hwtstamp_config` mirrors `struct hwtstamp_config` and adds original `ifreq`, copy-back state, timestamp source, and provider qualifier.
- `hwtstamp_config_to_kernel()`, `hwtstamp_config_from_kernel()`, and `kernel_hwtstamp_config_changed()` convert and compare configurations.

## Control Flow
Timestamp configuration enters from UAPI `hwtstamp_config`, is copied into `kernel_hwtstamp_config`, processed by kernel drivers or PHY/netdev providers, and copied back to UAPI form when needed. Change detection compares only flags, TX type, and RX filter.

## Dependencies
The header depends on `uapi/linux/net_tstamp.h` and generated ethtool netlink timestamping definitions. It references RCU, PHY, and ifreq types through normal include context.

## Integration Points
It integrates socket timestamping UAPI, netdevice ioctl/netlink configuration paths, PHY timestamp providers, and drivers that support hardware timestamping.

## Risks
Legacy lower-driver implementations may copy the ioctl request back to userspace, so `copied_to_user` must be respected to avoid duplicate or inconsistent copy-out. Provider source and qualifier must match the actual timestamp source, or users can receive misleading hardware timestamp configuration.

## Test/Build Signals
Build signals include drivers and timestamping core compilation. Runtime tests should cover software/hardware mask handling, netdev versus PHY provider selection, config conversion round trips, unchanged/changed detection, and legacy ioctl copy-back paths.
