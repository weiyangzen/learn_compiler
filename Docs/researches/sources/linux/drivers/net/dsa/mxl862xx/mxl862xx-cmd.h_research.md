# Research: sources/linux/drivers/net/dsa/mxl862xx/mxl862xx-cmd.h

## Purpose

This header defines MxL862xx firmware command IDs and MDIO MMD register constants used by the host API transport.

## Important APIs and Data Structures

- MMD constants define device/register layout for control, length/return, and data windows.
- Magic base values group command spaces: common, bridge, bridge port, CTP, QoS, RMON, switch MAC, extended VLAN, VLAN filter, STP, special tag, internal GPY, and system misc.
- Command macros combine magic bases with operation offsets, such as `MXL862XX_BRIDGE_ALLOC`, `MXL862XX_MAC_TABLEENTRYADD`, `MXL862XX_EXTENDEDVLAN_SET`, and `SYS_MISC_FW_VERSION`.
- `MMD_API_MAXIMUM_ID` defines the highest regular API ID range.

## Control Flow

The header has no runtime control flow. Command IDs are passed to the transport wrapper, which writes them into the control register and waits for firmware completion.

## Dependencies

It is self-contained aside from standard preprocessor support. The numeric command IDs must match the firmware ABI and payload structures in `mxl862xx-api.h`.

## Integration Points

MxL862xx core driver operations use these command IDs when calling `mxl862xx_api_wrap()`. `mxl862xx-host.c` uses the MMD register layout and enforces command-level CRC handling.

## Risks

Incorrect command values can invoke the wrong firmware operation with a valid-looking payload. Duplicated numeric values may be intentional aliases or API quirks, so changes must be firmware-backed. MMD constants are also duplicated in `mxl862xx-host.c`; drift between the two definitions would be dangerous.

## Test and Build Signals

Compilation verifies macro availability for driver users. Runtime validation comes from successful firmware responses for each command family and absence of command error logs from `mxl862xx_send_cmd()`.
