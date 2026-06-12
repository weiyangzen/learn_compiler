# Research: sources/linux/drivers/thunderbolt/sb_regs.h

## Purpose

`sb_regs.h` defines USB4 sideband register offsets, opcodes, metadata masks, and lane-margining bitfields used for communication with routers and retimers over sideband channels.

## Important APIs and Data Structures

- Register offsets include vendor ID, product ID, firmware version, debug registers, opcode, metadata, link configuration, TXFFE controls, version, and data.
- `enum usb4_sb_opcode` defines sideband commands for error/status, router offline, retimer enumeration, inbound SBTX setup/teardown, retimer queries, NVM sector/offset/write/auth/read, and lane margining.
- NVM metadata includes `USB4_SB_METADATA_NVM_AUTH_WRITE_MASK`.
- Lane-margining capability/result/control macros decode hardware and software margining support, lane independence, voltage/time support, offsets, BER ranges, counters, and result fields.

## Control Flow

This header has no executable control flow. It supplies constants consumed by USB4 sideband helpers and retimer code when issuing commands or decoding responses from sideband register reads.

## Dependencies

- Relies on kernel bit helpers such as `BIT()` and `GENMASK()` through the include context of users.
- Used by code that knows the sideband target type, retimer index, and transport mechanism.

## Integration Points

- `retimer.c` uses vendor/product register offsets and sideband retimer operations built on these opcodes.
- USB4 port/router helper code uses the NVM opcodes to implement retimer and switch NVM operations.
- Debugfs lane-margining code uses the margining capability and result masks when enabled.

## Risks

- Opcode values are four-character hardware protocol constants encoded as integers; changing values breaks sideband communication.
- Lane-margining fields overlap by command/context, so callers must use masks with the matching opcode response.
- Register offsets are shared by routers and retimers but target semantics differ; callers must pass the correct sideband target.

## Test and Build Signals

- Build coverage comes from retimer, USB4 sideband, NVM, and lane-margining users.
- Runtime signals include successful retimer enumeration, NVM sector size/read/write/auth operations, and margining capability reads.
- Sideband failures usually surface as `-ENODEV`, timeout, or command-specific errors in callers.
