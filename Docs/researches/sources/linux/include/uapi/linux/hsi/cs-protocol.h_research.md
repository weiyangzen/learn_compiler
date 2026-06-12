# Research: sources/linux/include/uapi/linux/hsi/cs-protocol.h

## Purpose
This header defines the character-device protocol ABI for cellular speech over HSI/CMT speech. It names the device, protocol version, command encoding, state values, feature bits, buffer configuration, timestamp records, mmap control block, and ioctls.

## Important APIs and Data Structures
`CS_DEV_FILE_NAME`, `CS_IF_VERSION`, `CS_CMD()`, `CS_ERROR`, data-ready/sent commands, state constants, and feature bits define protocol status. `struct cs_buffer_config`, `cs_timestamp`, and `cs_mmap_config_block` describe shared buffers and timing metadata. Ioctls include `CS_GET_STATE`, `CS_SET_WAKELINE`, `CS_GET_IF_VERSION`, and `CS_CONFIG_BUFS`.

## Control Flow
User space opens `/dev/cmt_speech`, queries version/state, configures RX/TX buffers, optionally mmaps the config block, and responds to command/state changes while exchanging speech data.

## Dependencies
It includes `<linux/types.h>` and `<linux/ioctl.h>`.

## Integration Points
The header integrates with HSI-based modem/speech drivers and user-space telephony components that exchange framed speech buffers with modem firmware.

## Risks
Buffer counts are bounded by `CS_MAX_BUFFERS`; mismatched buffer sizes or feature assumptions can break data flow. Command IDs pack command and domain bits, so masks and shifts must be used consistently.

## Test and Build Signals
Build signals include telephony users and drivers compiling against the ioctls. Runtime signals include version negotiation, state transitions from closed to configured, successful buffer setup, timestamp updates, and data-ready/data-sent command handling.
