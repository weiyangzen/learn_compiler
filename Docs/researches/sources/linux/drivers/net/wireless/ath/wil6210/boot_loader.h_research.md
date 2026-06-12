# Research: sources/linux/drivers/net/wireless/ath/wil6210/boot_loader.h

## Purpose
`boot_loader.h` defines the memory-mapped boot-loader register layouts used by the wil6210 driver to read boot readiness, hardware identity, MAC address, boot-loader version, assertion state, and shutdown handshake state.

## Important APIs and Data Structures
- `struct bl_dedicated_registers_v1` is the newer packed layout with ready flag, structure version, RF/baseband IDs, MAC address, boot-loader version fields, assert details, shutdown handshake, reserved space, and magic number.
- `struct bl_dedicated_registers_v0` is the legacy packed layout with ready flag, structure version, RF type, baseband type, and MAC address.
- `BL_READY` marks boot-loader readiness in the v0 layout.
- `BL_SHUTDOWN_HS_GRTD`, `BL_SHUTDOWN_HS_RTD`, and `BL_SHUTDOWN_HS_PROT_VER(x)` define shutdown handshake bits/protocol extraction for v1.

## Control Flow
- Driver boot code can poll `boot_loader_ready` until `BL_READY` appears, then inspect the structure version to choose the v0 or v1 layout.
- Version-specific fields provide RF/baseband identity and boot-loader version data before firmware operation.
- Shutdown code can coordinate with boot-loader state through the handshake bits.

## Dependencies
- Uses fixed-width little-endian kernel types `__le16` and `__le32`, packed layout attributes, and `BIT()`.
- `BL_SHUTDOWN_HS_PROT_VER()` depends on `WIL_GET_BITS`, defined elsewhere in wil6210 headers.
- The field comments encode fixed device memory offsets, making the structure an ABI with device firmware/boot ROM.

## Integration Points
- Firmware/bootstrap code in the wil6210 driver includes this header to interpret the dedicated boot-loader register block.
- The MAC address read here can seed the network device permanent address.
- RF/baseband fields influence hardware capability and diagnostics.

## Risks
- Packed layout and exact field offsets are hardware ABI; reordering or widening fields would break register interpretation.
- Endianness conversion is required by consumers; fields are little-endian even on hosts that may not be.
- The v0 and v1 structures encode `rf_type` differently, so version detection must be correct before casting.

## Test and Build Signals
- Compile signal is availability of endian types, `BIT`, and `WIL_GET_BITS`.
- Runtime boot tests should verify readiness polling, MAC address extraction, RF/baseband reporting, boot-loader version reporting, and clean shutdown handshake on hardware supporting v1.
