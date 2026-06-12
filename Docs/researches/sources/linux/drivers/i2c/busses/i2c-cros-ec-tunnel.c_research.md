# Research: sources/linux/drivers/i2c/busses/i2c-cros-ec-tunnel.c

## Purpose
This driver exposes a Linux I2C adapter that tunnels transactions through a ChromeOS Embedded Controller. It translates `struct i2c_msg` arrays into `EC_CMD_I2C_PASSTHRU` requests and copies returned read data back into the caller's I2C messages.

## Important APIs/Data Structures
`struct ec_i2c_device` stores the Linux adapter, parent `struct cros_ec_device`, remote EC bus number, and small request/response buffers. The EC protocol structures are `struct ec_params_i2c_passthru`, `struct ec_params_i2c_passthru_msg`, and `struct ec_response_i2c_passthru`. The adapter uses `ec_i2c_algorithm` with `ec_i2c_xfer()` and reports `I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL`.

## Control Flow
`ec_i2c_probe()` obtains the parent EC device, verifies `cmd_xfer`, reads the `google,remote-bus` property, initializes adapter metadata, and calls `i2c_add_adapter()`. `ec_i2c_xfer()` computes request and response sizes, allocates one `cros_ec_command` large enough for either direction, constructs the EC payload with `ec_i2c_construct_message()`, sends it through `cros_ec_cmd_xfer_status()`, and parses the EC response with `ec_i2c_parse_response()`. Response parsing maps EC timeout, NAK, error, and protocol-length failures to Linux errno values.

## Dependencies
The file depends on ChromeOS EC platform data/protocol headers, Linux platform/ACPI/OF device matching, and I2C core. It binds OF compatible `google,cros-ec-i2c-tunnel` and ACPI ID `GOOG0012`.

## Integration Points
The tunnel is a child platform device of the EC device. Adapter ACPI companion and OF node are propagated from the platform device so child I2C devices can be described normally. `bus->remote_bus` selects the EC-side bus port.

## Risks
The request is allocated dynamically because transfer size may exceed the inline buffers, but EC firmware and command size still constrain transactions. Ten-bit addresses are rejected. Response parsing trusts the original read lengths once the EC reports no protocol error. Misdescribed `google,remote-bus` or missing EC transport support prevents probe.

## Test/Build Signals
Build signals are availability of ChromeOS EC protocol headers and platform driver support. Runtime signals include adapter registration, successful EC passthrough command completion, expected errno mapping for EC NAK/timeout/error status, and removal via `i2c_del_adapter()`.
