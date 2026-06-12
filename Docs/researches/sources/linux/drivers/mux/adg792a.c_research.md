# Research: sources/linux/drivers/mux/adg792a.c

## Purpose
This driver exposes Analog Devices ADG792A/ADG792G triple 4:1 I2C multiplexers through the generic mux framework. It supports either one parallel controller for all three muxes or three independent controllers depending on `#mux-control-cells`.

## Important APIs/Data Structures
- `adg792a_write_cmd()` sends a one-byte command/data pair over SMBus byte-data transactions and can assert reset.
- `adg792a_set()` implements `struct mux_control_ops.set`.
- `devm_mux_chip_alloc()` allocates one or three mux controls; `devm_mux_chip_register()` publishes them.
- Device ID tables cover I2C names and OF compatibles `adi,adg792a` and `adi,adg792g`.

## Control Flow
Probe verifies SMBus byte-data support, reads `#mux-control-cells`, allocates a mux chip, resets/disables all switches, parses optional `idle-state`, configures each controller for four states, then registers the mux chip. Selection maps framework states to ADG792A command bytes, using all-mux commands in parallel mode and per-controller commands in independent mode.

## Dependencies
The file depends on I2C/SMBus, device properties, module registration, and `<linux/mux/driver.h>`. It uses generic idle constants such as `MUX_IDLE_AS_IS` and `MUX_IDLE_DISCONNECT`.

## Integration Points
Consumers reference this provider through mux phandles in firmware. The driver parent device is the `i2c_client`, and mux-core later calls `adg792a_set()` whenever a consumer selects or deselects a state.

## Risks
`#mux-control-cells >= 2` is rejected, so binding mismatches prevent probe. The idle-state validation accepts `0 ... 4` even though `states` is set to four, making state `4` worth scrutiny against the generic core's valid range. Probe also assumes reset/disable succeeds before registration.

## Test/Build Signals
Build requires `CONFIG_MUX_ADG792A` with I2C support. Runtime signals include probe success logs distinguishing triple-pole vs three single-pole registration and error logs for invalid idle states or failed SMBus operations.
