# Research: sources/linux/drivers/firmware/raspberrypi.c

## Purpose
This driver provides the Raspberry Pi firmware property-channel interface over the BCM2835 mailbox. It exports synchronous property calls for other kernel drivers and registers auxiliary platform devices for Raspberry Pi hwmon and clock support.

## Important APIs/Data Structures
`struct rpi_firmware` stores the mailbox client/channel, completion, enabled flags, and a reference-counted consumer lifetime. Public exports include `rpi_firmware_property_list()`, `rpi_firmware_property()`, `rpi_firmware_clk_get_max_rate()`, `rpi_firmware_find_node()`, `rpi_firmware_get()`, `rpi_firmware_put()`, and `devm_rpi_firmware_get()`.

## Control Flow
Probe allocates firmware state, configures a blocking mailbox client with a receive callback, requests channel 0, initializes completion and kref state, stores driver data, prints firmware revision, and registers hwmon/clock child devices when appropriate. Property calls allocate coherent DMA memory, wrap caller tags with the firmware request header and end tag, send the bus address over mailbox channel 8, wait up to one second for completion, checks firmware status, copies response tags back, and frees the buffer.

## Dependencies
The driver depends on mailbox client/controller APIs, DMA coherent allocation, device tree matching, platform device registration, kref lifetime management, and Raspberry Pi firmware tag definitions from `soc/bcm2835/raspberrypi-firmware.h`.

## Integration Points
Other Raspberry Pi platform drivers acquire a firmware handle by DT node and call exported property helpers. The clock driver may be registered manually for older DTs without a firmware clocks child node. The hwmon device is registered only after a successful throttling property query. Shutdown sends `RPI_FIRMWARE_NOTIFY_REBOOT`.

## Risks
All property transactions are serialized by a global mutex and use a fixed one-second timeout. The property-list path uses `GFP_ATOMIC` coherent allocation, which can fail under pressure. The firmware rejects packets of roughly 1 MiB or larger, logged only with `WARN_ON`. Consumers must balance `rpi_firmware_get()` with `rpi_firmware_put()` or use the devm wrapper.

## Test/Build Signals
Runtime signals include firmware revision logging, successful mailbox channel acquisition, working property reads such as throttling and max clock rate, registered `raspberrypi-hwmon` and `raspberrypi-clk` devices where expected, and absence of mailbox timeout warnings. Build requires mailbox and Raspberry Pi firmware headers.
