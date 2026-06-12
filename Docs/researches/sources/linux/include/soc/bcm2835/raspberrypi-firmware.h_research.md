# Research: sources/linux/include/soc/bcm2835/raspberrypi-firmware.h

## Purpose
Declares the Raspberry Pi firmware property mailbox interface, property tags, clock identifiers, request structures, and helper APIs used by kernel drivers to query or command VideoCore firmware.

## Important APIs/Data Structures
Key definitions include firmware property status codes, `struct rpi_firmware_property_tag_header`, the large `enum rpi_firmware_property_tag` for board info, clocks, power, voltage, temperature, GPIO, framebuffer, VCHIQ, command line, and DMA channels, plus `enum rpi_firmware_clk_id` and `struct rpi_firmware_clk_rate_request`. Public APIs include `rpi_firmware_property()`, `rpi_firmware_property_list()`, reference get/put helpers, firmware node lookup, managed get, and max-clock-rate lookup. Disabled-config stubs return `-ENOSYS`, `NULL`, or `UINT_MAX` as appropriate.

## Control Flow
Drivers obtain a firmware handle from a device-tree node, prepare a tag-specific request buffer with little-endian payload fields, submit a single property or property list, inspect firmware status/response sizes, and release the handle. Clock helpers wrap common clock-rate queries.

## Dependencies
Includes `<linux/types.h>` and `<linux/of_device.h>`, and uses device-tree, device-managed lifetime, endian conversion, and optional `CONFIG_RASPBERRYPI_FIRMWARE` support.

## Integration Points
Shared by Raspberry Pi clock, power, framebuffer, GPIO, thermal, VCHIQ, reset, and platform drivers that need firmware-mediated operations. The tag enum is the common namespace for mailbox property messages.

## Risks
Firmware buffers must be correctly sized, aligned, and little-endian; wrong tag payload layout can produce confusing firmware errors. Callers must handle disabled firmware support through stubs. Some tags modify global power/clock/display state, so requests need serialization and error checking in the implementation.

## Test/Build Signals
Build signals include users compiling both with and without `CONFIG_RASPBERRYPI_FIRMWARE`. Runtime signals include successful property status, correct board/clock/power responses, sane stub behavior when disabled, and no malformed property-list responses.
