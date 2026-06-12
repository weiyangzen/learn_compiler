# Research: sources/linux/drivers/net/mdio/mdio-mvusb.c

## Purpose
Implements the Marvell USB-to-MDIO adapter as a USB driver exposing a clause 22 `mii_bus`.

## Important APIs/Data Structures
`struct mvusb_mdio` stores the USB device, registered MDIO bus, and a four-word little-endian command buffer. Bus callbacks are `mvusb_mdio_read` and `mvusb_mdio_write`.

## Control Flow
USB probe allocates a managed MDIO bus, initializes unexplained preamble words from reverse-engineered USB traces, sets C22 callbacks, stores interface data, and registers OF PHY children. Reads send a six-byte command over bulk OUT endpoint 2 and read two bytes from bulk IN endpoint 6. Writes send an eight-byte command containing address and value. Disconnect unregisters the bus.

## Dependencies
Depends on USB core, OF MDIO, PHYLIB, little-endian helpers, and the adapter's fixed VID/PID.

## Integration Points
Matches USB vendor ID `0x1286` and product `0x1fa4`. It allows MDIO access to Marvell development-board adapters using normal PHYLIB consumers.

## Risks
The protocol and endpoint numbers are reverse engineered and fixed. USB bulk timeouts are 100 ms. Only C22 operations are provided, and OF node availability determines child registration.

## Test/Build Signals
Build under `CONFIG_MDIO_MVUSB`. Runtime signals include USB probe for the VID/PID, successful bulk read/write commands, OF PHY registration, and bus unregister on disconnect.
