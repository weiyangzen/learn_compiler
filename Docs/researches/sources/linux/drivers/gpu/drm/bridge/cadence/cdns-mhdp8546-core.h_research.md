# Research: sources/linux/drivers/gpu/drm/bridge/cadence/cdns-mhdp8546-core.h

## Purpose

This header defines the register map, protocol constants, and shared data structures for the Cadence MHDP8546 DisplayPort bridge driver and its HDCP/platform wrapper files.

## Important APIs/Data Structures

- Register macros cover firmware control, mailbox, software events, DPTX clock/reset, source video interface, PHY training, DP framer, stream, lane, and DPTX mailbox command definitions.
- `struct cdns_mhdp_link`, `struct cdns_mhdp_host`, and `struct cdns_mhdp_sink` track link rate, lane count, training capabilities, enhanced framing, scrambler, fast link, and SSC state.
- `struct cdns_mhdp_display_fmt` stores color format, bpc, and y-only state for bandwidth and MSA programming.
- `enum mhdp_hw_state` describes firmware-ready versus stopped state for driver removal and delayed bridge attachment.
- `struct mhdp_platform_ops` and `struct cdns_mhdp_platform_info` describe SoC wrapper hooks and input bus flags.
- `struct cdns_mhdp_hdcp` stores HDCP work, mutex, content-protection value, and content type.
- `struct cdns_mhdp_device` is the full bridge object shared by core, HDCP, and platform wrappers.
- `cdns_mhdp_wait_for_sw_event()` is exported to HDCP code for firmware event waits.

## Control Flow

- The core driver uses register macros for firmware activation, mailbox commands, DP AUX, link training, HPD, and stream configuration.
- Platform wrappers populate `info->ops` and `info->input_bus_flags`, which the core consumes during probe/enable/check.
- HDCP code uses the SAPB register pointers, mailbox constants, software event bits, and `cdns_mhdp_hdcp` state embedded in `struct cdns_mhdp_device`.
- `sw_events_wq` and `sw_events` coordinate IRQ events from the core with synchronous waiters such as HDCP authentication.

## Dependencies

- Linux bit, mutex, and spinlock primitives.
- DRM DP helper, bridge, and connector types.
- Forward-declared clock, device, and PHY types.
- Consumers include `cdns-mhdp8546-core.c`, `cdns-mhdp8546-hdcp.c`, and `cdns-mhdp8546-j721e.c`.

## Integration Points

- The header is the ABI between the MHDP core and optional HDCP/J721E support inside this driver directory.
- `struct cdns_mhdp_device` embeds both DRM bridge and DP AUX state so bridge callbacks and AUX callbacks share link and firmware state.
- Software event bits are shared by HPD, HDCP, and any future firmware-event consumers.

## Risks

- Register macro mistakes are high impact because most mailbox and framer commands are raw firmware/hardware protocol values.
- `struct cdns_mhdp_device` contains several independent synchronization domains; callers must respect `mbox_mutex`, `link_mutex`, and `start_lock` ownership rules documented in comments.
- `hw_state` supports only ready/stopped transitions; adding suspend-like states would require changes in attach, firmware callback, and removal.
- HDCP and non-HDCP code share software events and mailbox state, so event bit ownership must remain explicit.

## Test/Build Signals

- Compiling core plus optional HDCP and J721E objects verifies the shared type declarations.
- Runtime tests that exercise HPD, DP AUX, link training, and HDCP validate the register/event definitions.
- Lockdep-enabled testing is useful for mailbox, link, and start-lock ordering.
