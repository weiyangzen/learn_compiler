# Research: sources/linux/drivers/tty/ipwireless/setup_protocol.h

## Purpose

`setup_protocol.h` defines the packed on-wire setup protocol messages exchanged with IPWireless firmware. It gives numeric signal IDs, timeouts, and compact structures for version negotiation, channel configuration, open/close, info, and reboot messages.

## Important APIs/Data Structures

- `TL_SETUP_VERSION` is the supported setup/transport protocol version.
- Version query timing constants are `TL_SETUP_VERSION_QRY_TMO` and `TL_SETUP_MAX_VERSION_QRY`.
- Signal numbers include version query/response, config/config-done, open, close, info/ack, and reboot/ack messages.
- Packed message structures include:
  - `tl_setup_get_version_qry` and `tl_setup_get_version_rsp`.
  - `tl_setup_config_msg` and `tl_setup_config_done_msg`.
  - `tl_setup_open_msg` and `tl_setup_close_msg`.
  - `tl_setup_info_msg` and `tl_setup_info_msg_ack`.
  - `tl_setup_reboot_msg` and `tl_setup_reboot_msg_ack`.

## Control Flow

This header does not implement behavior, but the protocol implied by its structures is: query firmware version, configure channels with port and priority data, receive configuration completion, open/close channels, exchange informational messages with acknowledgements, and acknowledge reboot signaling.

## Dependencies

- No external kernel APIs beyond the compiler's packed-structure support.
- The users of this header must understand IPWireless transport framing and supply the actual send/receive sequencing.

## Integration Points

- Intended for the IPWireless hardware/setup implementation, which is outside this work item but included by the same driver family.
- Signal numbers and structure layouts form a binary contract with card firmware; fields are byte-sized and packed to avoid host padding.

## Risks

- Structure layout is protocol ABI; adding fields, changing types, or removing `__packed__` would break firmware communication.
- The comment notes signal numbers `0-9` are obsolete and must not be reused.
- Timeout and retry constants affect setup robustness on slow or unreliable cards.

## Test/Build Signals

- Build signals are limited to users compiling with the expected packed structures.
- Runtime protocol validation would require observing successful firmware version negotiation, channel configuration completion, and correct reboot/info acknowledgements in the hardware layer.
