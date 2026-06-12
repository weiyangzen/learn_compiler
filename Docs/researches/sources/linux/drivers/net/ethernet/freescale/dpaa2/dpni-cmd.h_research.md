# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpni-cmd.h

## Purpose
`dpni-cmd.h` defines the low-level Management Complex command ABI for DPAA2 Network Interface objects. It assigns command IDs and versions, declares packed command/response payloads, and provides bitfield helpers used by `dpni.c` to serialize DPNI configuration requests.

## Important APIs and Data Structures
- Version constants identify DPNI API 7.3 and command encoding versions 1, 2, and 3.
- `DPNI_CMD()`, `DPNI_CMD_V2()`, and `DPNI_CMD_V3()` combine operation IDs with command version bits.
- Command IDs cover lifecycle, enable/reset, IRQs, buffer pools/layout, errors, queue IDs, link, MAC/VLAN filters, RX distribution, QoS/FS tables, queues, congestion, taildrop, offloads, shaping, and PTP single-step configuration.
- `DPNI_MASK`, `dpni_set_field()`, and `dpni_get_field()` manipulate sub-byte command fields.
- Payload structures encode every MC request/response used by `dpni.c`, including pool arrays, IRQ controls, attributes, buffer layout, offloads, link state/config, MAC addresses, distribution extracts, queue configs, taildrop, QoS/FS entries, congestion notifications, TX shaping, single-step PTP, and VLAN IDs.

## Control Flow
- The header has no runtime control flow.
- `dpni.c` follows a repeated pattern: zero a command envelope, encode a `DPNI_CMDID_*` header, cast params to the corresponding payload struct, fill little-endian fields and bitfields, send via `mc_send_command()`, and decode response fields.
- Extended key/distribution payloads are first prepared in caller-provided DMA-able buffers, whose IOVA is then passed through command structures.

## Dependencies
- Uses kernel endian integer types and bit helpers such as `GENMASK`.
- Must stay synchronized with semantic declarations in `dpni.h` and the implementation in `dpni.c`.
- Relies on MC command envelope sizing and token semantics from `linux/fsl/mc.h` through implementation users.

## Integration Points
- Private command-layout header for DPNI wrapper functions in `dpni.c`.
- DPKG extraction structures from `dpkg.h` are serialized into `dpni_dist_extract` and related extended distribution buffers.
- Queue, congestion, taildrop, and distribution layouts are consumed by the main DPAA2 Ethernet driver and any code that configures DPNI objects.

## Risks
- This is firmware ABI surface: field order, padding, endianness, command version, or bitfield shift mistakes can silently misconfigure hardware.
- Bitfield setters OR into target bytes; all command payloads must be zero-initialized before setting fields.
- Some commands use versioned IDs (`SET_POOLS` v3, `SET_TX_SHAPING` v2, `GET_SINGLE_STEP_CFG` v2); using the wrong version breaks compatibility even when payload fields look correct.
- DMA IOVA fields for keys/rules/congestion context are opaque to this header; callers must ensure buffer lifetime, alignment, and size are valid.

## Test/Build Signals
- Compile coverage comes through `dpni.c`; structure or macro drift should produce field-name or size warnings/errors.
- Firmware smoke tests should exercise representative commands from each family: lifecycle, IRQ, pool/layout, link, MAC/VLAN, distribution, queue, QoS/FS, congestion, taildrop, offload, shaping, and PTP.
- ABI tests should compare serialized command bytes for known inputs, especially bit-packed booleans, queue destination fields, taildrop units, and distribution extract encodings.
