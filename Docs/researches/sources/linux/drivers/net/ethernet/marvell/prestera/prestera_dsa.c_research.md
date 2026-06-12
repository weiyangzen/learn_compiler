# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_dsa.c

## Purpose

This file parses and builds the 16-byte Prestera DSA tag used between the CPU and switch hardware. It extracts ingress metadata from "To CPU" tags and builds minimal "From CPU" tags for transmit.

## Important APIs and Data Structures

- `prestera_dsa_parse(struct prestera_dsa *dsa, const u8 *dsa_buf)` decodes four big-endian 32-bit DSA words into `struct prestera_dsa`.
- `prestera_dsa_build(const struct prestera_dsa *dsa, u8 *dsa_buf)` encodes a `struct prestera_dsa` into four big-endian words.
- Bit definitions such as `PRESTERA_DSA_W0_CMD`, `PRESTERA_DSA_W0_DEV_NUM`, `PRESTERA_DSA_W3_DST_EPORT`, and `PRESTERA_DSA_W1_MASK_CPU_CODE` define the firmware/hardware tag layout.
- `PRESTERA_DSA_VID` and `PRESTERA_DSA_DEV_NUM` are helper masks used to combine split VID and device-number fields.

## Control Flow

`prestera_dsa_parse()` reads four big-endian words from the tag buffer and converts them to host order. It checks that the command is `PRESTERA_DSA_CMD_TO_CPU` and that the extended bits in words 0, 1, and 2 are present. It then extracts VLAN tag state, CFI, priority, VID, hardware device number, source port number, and CPU code. Some fields are split across words, so the parser combines low and high portions.

`prestera_dsa_build()` initializes four zeroed host-order words, sets the command to `PRESTERA_DSA_CMD_FROM_CPU`, encodes hardware device and destination eport fields, sets the required extension bits, then writes the words to the output buffer in network order.

## Dependencies

The file depends on Linux bitfield helpers, endian conversion helpers, and the public `prestera_dsa.h` structures. It does not call other Prestera subsystems, but the produced metadata is expected to line up with RX/TX and devlink trap handling.

## Integration Points

- RX code uses the parser to recover ingress port, device, VLAN metadata, and firmware CPU code.
- TX code uses the builder to target a hardware port and device when transmitting from CPU.
- The `cpu_code` parsed here is the input used by devlink trap reporting in the devlink layer.

## Risks

- Tag layout is hard-coded. Hardware or firmware ABI changes require synchronized mask updates.
- The parser casts `u8 *` to `__be32 *`; callers should provide sufficiently aligned buffers or rely on architectures tolerating the access pattern.
- Only `TO_CPU` parsing is accepted. Other DSA command types return `-EINVAL`.
- The builder only emits core device/eport fields and extension bits; VLAN fields are not populated on transmit.

## Test and Build Signals

- Build signal is successful compilation with bitfield macros and endian helpers.
- Unit-style validation can feed known 16-byte DSA tags and verify decoded device, port, VLAN, and CPU code.
- TX validation can build a tag and compare the resulting big-endian fields against the hardware format.
- Packet-path testing should verify that RX traps and normal CPU-directed packets resolve to the expected Prestera port.
