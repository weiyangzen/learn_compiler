# Research: sources/linux/drivers/usb/misc/usb251xb.c

## Purpose

`usb251xb.c` configures Microchip USB2422/USB251xB/USB2517 USB 2.0 hub controllers over SMBus/I2C or through a platform-only reset/default path. It reads device-tree properties into hub register values, controls reset and regulator sequencing, and attaches the hub by writing the internal register image.

## Important APIs and Data Structures

- `struct usb251xb` stores device, optional I2C client, regulator, reset GPIO, register image fields, string descriptors, port maps, power/current settings, and status command.
- `struct usb251xb_data` describes chip variants: product ID, downstream port count, LED support, battery charging support, and product string.
- `usb251xb_get_ofdata` maps device-tree properties into `struct usb251xb`.
- `usb251xb_connect` builds the 256-byte register image and writes it in 16-byte SMBus blocks, or resets the hub for default configuration when no I2C client exists.
- I2C and platform entry points share `usb251xb_probe`, suspend, and resume helpers.

## Control Flow

The I2C probe allocates hub state, records the client, and calls the shared probe. The platform probe does the same without an I2C client. Shared probe reads OF match data and device-tree properties when available, checks that a reset GPIO controller is not on the same I2C segment as the hub when bus locking is needed, enables the `vdd` regulator with a managed disable action, and calls `usb251xb_connect`.

`usb251xb_connect` handles three modes: platform/no-I2C default reset, `skip-config` attach-only command, or full register programming. Full programming populates IDs, config bytes, port masks, current limits, UTF-16LE string storage, battery/boost/map registers, and status attach. Before programming it toggles reset with I2C segment locking when applicable, then writes the register image in fixed-size blocks. Suspend disables the regulator; resume re-enables it and reconnects/reprograms the hub.

## Dependencies

The driver depends on I2C/SMBus, platform driver APIs, device tree, GPIO descriptors, GPIO chip introspection when `CONFIG_GPIOLIB` is enabled, regulators, UTF-8 to UTF-16 conversion, and delay helpers. It relies on compatible strings in the OF table to select chip-specific port and feature metadata.

## Integration Points

- OF compatible strings cover `microchip,usb2422`, `microchip,usb2512b`, `usb2512bi`, `usb2513b`, `usb2513bi`, `usb2514b`, `usb2514bi`, `usb2517`, and `usb2517i`.
- Registers both an I2C driver and a platform driver under `usb251xb`.
- Consumes device-tree properties such as `skip-config`, reset GPIO, IDs, power mode, over-current behavior, disabled/non-removable ports, current limits, strings, `boost-up`, and `swap-dx-lanes`.
- Uses a `vdd` regulator and optional reset GPIO to sequence the hub.

## Risks

Reset timing is sensitive because SMBus SCL is multiplexed with configuration selection; the code explicitly rejects reset GPIO controllers on the same I2C bus to avoid deadlock and invalid configuration latching. Device-tree property validation is mostly range clamping and warnings, so invalid board data can still produce undesired hub behavior. Full configuration writes every 16-byte block of the 256-byte register image; partial failures leave the hub possibly reset but unattached or partially configured.

## Test and Build Signals

Build signals are successful I2C and platform driver compilation with OF, regulator, GPIO, and NLS support. Runtime success includes `Hub configuration was successful.` and `Hub probed successfully` logs or default-configuration attach on platform-only use. Failure signals include reset GPIO/I2C-bus conflict messages, regulator enable failures, invalid OF data, SMBus block write errors, and failed reconnect after resume.
