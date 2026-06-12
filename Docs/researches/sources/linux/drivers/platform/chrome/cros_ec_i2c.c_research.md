# Research: sources/linux/drivers/platform/chrome/cros_ec_i2c.c

## Purpose
This file implements the I2C transport for the ChromeOS EC core. It supports protocol v3 packet transfer and legacy v2 command transfer over I2C, then registers the transport with the shared EC core.

## Important APIs/Data Structures
`struct ec_host_request_i2c` and `struct ec_host_response_i2c` wrap protocol v3 host request/response headers with I2C-specific leading bytes. `cros_ec_pkt_xfer_i2c()` handles protocol v3, while `cros_ec_cmd_xfer_i2c()` handles protocol v2. Probe fills `ec_dev->cmd_xfer`, `ec_dev->pkt_xfer`, `irq`, `priv`, and `phys_name`.

## Control Flow
Protocol v3 transfer sizes input/output buffers against `ec_dev->din_size` and `dout_size`, builds a request through `cros_ec_prepare_tx()`, performs a combined write/read `i2c_transfer()`, interprets EC result codes, validates response header length, data length, and checksum, then copies payload to `msg->data`. Legacy transfer allocates temporary buffers, builds command/version/length/checksum framing, performs the combined I2C transaction, validates result, length, and checksum, and returns received length. Probe allocates and registers the core EC device; remove unregisters it.

## Dependencies
The driver depends on I2C, ACPI/OF matching, interrupts, Chrome EC core/protocol helpers, and PM sleep hooks.

## Integration Points
It binds to OF compatible `google,cros-ec-i2c`, ACPI ID `GOOG0008`, and I2C id `cros-ec-i2c`. It passes suspend/resume to `cros_ec_suspend()` and `cros_ec_resume()`.

## Risks
`ec_dev->dout` is temporarily incremented before `cros_ec_prepare_tx()` and decremented afterward; early exit before decrement would corrupt the pointer, but the current `goto done` after prepare failure occurs before the decrement. Protocol fallback relies on v2 ECs returning invalid-command with zero packet length to signal v3 unsupported. Transfers do not implement retries in this file despite Kconfig help mentioning retry behavior.

## Test/Build Signals
Build is controlled by `CONFIG_CROS_EC_I2C`. Runtime validation includes v3 command success, v2 fallback, checksum failure handling, reboot delay behavior, ACPI/OF matching, IRQ event flow through the core, and PM suspend/resume.
