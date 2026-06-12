# Research: sources/linux/drivers/thunderbolt/tb_msgs.h

## Purpose

`tb_msgs.h` defines packed wire-format messages used on Thunderbolt control channels, Intel Connection Manager (ICM) firmware interfaces, USB4 switch-operation proxy messages, and XDomain protocol messages. It is a protocol contract header rather than executable logic.

The definitions let the driver serialize and parse configuration packets, plug events, error notifications, device authorization messages, route discovery messages, XDomain link/property exchanges, and USB4 router operations.

## Important APIs and Data Structures

- `enum tb_cfg_space` names the hardware config spaces: hops, port, switch, and counters.
- `enum tb_cfg_error` includes standard control-channel errors and notification-like values such as DP bandwidth requests, DP connection changes, PCIe wake, link recovery, and asymmetric-link events.
- `struct tb_cfg_header` stores the route split into high and low fields; replies use bits in the `unknown` field.
- `struct tb_cfg_address` addresses read/write operations by offset, length, port, config space, and sequence number.
- `struct cfg_read_pkg`, `struct cfg_write_pkg`, `struct cfg_error_pkg`, `struct cfg_ack_pkg`, `struct cfg_event_pkg`, and `struct cfg_reset_pkg` describe raw config-channel packet payloads.
- `enum icm_pkg_code` and `enum icm_event_code` define firmware command and event identifiers for topology, driver readiness, approval, key management, XDomain control, preboot ACLs, and USB4 switch operations.
- Falcon Ridge, Alpine Ridge, Titan Ridge, and Ice Lake structures model generation-specific ICM responses and events.
- `struct icm_usb4_switch_op` and `struct icm_usb4_switch_op_response` wrap USB4 router operations through ICM firmware, including route, metadata, opcode, status, and up to 16 dwords of data.
- XDomain definitions include `struct tb_xdomain_header`, `enum tb_xdp_type`, typed XDP request/response structures, maximum property lengths, and `enum tb_xdp_error`.

## Control Flow

For native control-channel traffic, code fills or parses `tb_cfg_header` plus a packet-specific body. Config reads and writes use `cfg_read_pkg` and `cfg_write_pkg` with `tb_cfg_address`. Plug notifications arrive as `cfg_event_pkg`; in `tb.c`, those are decoded by `tb_handle_event()`, acknowledged, and converted into queued hotplug work. Error packets can be true errors or notifications; `TB_CFG_ERROR_DP_BW` is handled as a DP bandwidth allocation request.

For firmware-managed ICM flows, the first byte of `struct icm_pkg_header` selects one of the command/event codes. Older Falcon Ridge/Alpine Ridge messages use connection IDs, keys, link-depth fields, and multi-packet topology responses. Titan Ridge-style messages carry explicit route high/low fields for connected devices and XDomains. Driver-ready responses expose security level, RTD3 support, boot ACL information, protocol version, and NVM details depending on generation.

For USB4 router operations through ICM, the operation packet carries a route and opcode plus metadata and bounded data. The response returns the same routing/opcode context with a status and optional data.

For XDomain protocol, `tb_xdomain_header.length_sn` carries length and sequence-number fields. `tb_xdp_header` adds UUID and message type. Specific exchanges then request UUID, link state, link-state change, property data, or property-change notification, with union responses allowing either protocol data or `tb_xdp_error_response`.

## Dependencies

- Includes `<linux/types.h>` for fixed-width integer types and `<linux/uuid.h>` for UUID payloads.
- Uses `BIT()` and `GENMASK()` macros via the broader kernel include environment.
- Depends on packed bitfield layout matching the Thunderbolt/ICM/XDomain wire protocols.
- Is consumed by control-channel, ICM, XDomain, and native connection-manager code that already know packet type and expected size.

## Integration Points

- `tb.c` observes `struct cfg_event_pkg` for hotplug and `struct cfg_error_pkg` for notifications such as `TB_CFG_ERROR_DP_BW`.
- Control-channel helpers use `tb_cfg_header`, address packets, reset packets, and ACK/error definitions to implement config reads/writes and event acknowledgement.
- ICM implementation code uses generation-specific package structures for driver-ready negotiation, topology discovery, approval, key challenge, XDomain approval/disconnect, boot ACLs, and RTD3 veto events.
- USB4 switch-operation code can be routed natively or proxied through ICM using `icm_usb4_switch_op` structures.
- XDomain service code uses XDP definitions to exchange UUIDs, link state, and property blocks between domains.

## Risks

- These structures are protocol ABI definitions. Field-size, packing, bitfield, or endianness mistakes can corrupt control-channel or firmware communication.
- Several generations have similar but not identical ICM messages. Accidentally using Falcon Ridge layouts for Titan Ridge route-based events, or vice versa, would misidentify devices.
- `cfg_write_pkg.data[64]` is sized by the 6-bit length field, while lower transport layers may impose smaller practical limits. Callers must respect their transport maximums.
- XDomain property sizes are bounded by `TB_XDP_PROPERTIES_MAX_DATA_LENGTH` and `TB_XDP_PROPERTIES_MAX_LENGTH`; callers must validate lengths before trusting variable data.
- `ICM_FLAGS_SPEED_GEN3` and `ICM_FLAGS_WRITE` share the same bit value in different contexts. The meaning depends on the message being interpreted.

## Test/Build Signals

- Compile coverage should include native CM, ICM CM, and XDomain support so every message family is type-checked.
- Protocol tests should validate packet sizes, route encode/decode, config read/write address fields, plug-event ACK behavior, and error/notification handling.
- ICM tests should cover generation-specific driver-ready parsing, topology/route discovery, device approval, key challenge, XDomain approval/disconnect, and USB4 switch-operation proxy responses.
- XDomain tests should exercise UUID, link-state, property read, property-change, error responses, and boundary property lengths.
