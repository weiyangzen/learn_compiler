# Research: sources/linux/include/linux/i2c-of-prober.h

## Purpose
This header defines the Open Firmware dynamic I2C component prober. It supports probing optional components described in device tree, including helper callbacks for simple power and GPIO enable sequences.

## Important APIs/Data Structures
`struct i2c_of_probe_ops` provides optional `enable`, `cleanup_early`, and `cleanup` callbacks. `struct i2c_of_probe_cfg` supplies callbacks and a device-node type prefix. Under `CONFIG_OF_DYNAMIC`, `i2c_of_probe_component()` performs the probe. The simple helper path uses `struct i2c_of_probe_simple_opts` for compatible string, supply, GPIO, delays, and active polarity, plus `struct i2c_of_probe_simple_ctx` to store regulator and GPIO state. Helper callbacks and `i2c_of_probe_simple_ops` are declared for common one-supply/one-GPIO devices.

## Control Flow
The prober enables resources so candidate components respond, scans matching nodes, and if a component is found can release exclusive resources early before normal device probe. Cleanup balances enable and handles whether early cleanup already ran. The simple helper sequence configures GPIO inactive, enables the regulator, waits, asserts GPIO active, waits again, and later undoes resources.

## Dependencies
The active API depends on `CONFIG_OF_DYNAMIC`, device-tree nodes, regulator and GPIO descriptors, `msleep()` behavior in implementation, and device logging. The header includes `linux/kconfig.h` and `linux/types.h`.

## Integration Points
It integrates with I2C component discovery for devices like trackpads and touchscreens, OF dynamic node handling, regulator and GPIO frameworks, and drivers that need to identify which optional component is physically populated.

## Risks
Callbacks must not use devres APIs with the callback `dev` because the header explicitly restricts that parameter to logging. Resource cleanup must be correct across success, no-match, and deferred-probe paths. Delays and GPIO polarity must match hardware power sequencing.

## Test/Build Signals
Build with `CONFIG_OF_DYNAMIC` enabled and disabled. Runtime signals include successful component detection, `-EPROBE_DEFER` handling from enable, resource release through early and late cleanup, regulator/GPIO sequencing, and no-resource leaks when no component is found.
