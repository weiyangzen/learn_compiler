# Research: sources/linux/drivers/i2c/i2c-core-of.c

## Purpose

This file provides device-tree support for the I2C core. It converts OF child nodes into `i2c_board_info`, registers I2C clients for adapter child nodes, matches I2C devices against OF compatible strings, and handles dynamic OF add/remove notifications.

## Important APIs/Data Structures

- `of_i2c_get_board_info` fills `struct i2c_board_info` from an OF node's compatible-derived alias, `reg`, flags, and fwnode.
- `of_i2c_register_devices` walks an adapter's OF child nodes and registers available I2C clients.
- `i2c_of_match_device` wraps `of_match_device` and also supports sysfs-created I2C clients whose name matches an OF compatible string or compatible suffix.
- `i2c_of_notifier` handles dynamic OF reconfiguration when `CONFIG_OF_DYNAMIC` is enabled.
- OF flags such as `OF_POPULATED` prevent duplicate client creation.

## Control Flow

- During adapter registration, `of_i2c_register_devices` checks `adap->dev.of_node`, selects an optional `i2c-bus` child or the adapter node itself, and iterates available children.
- Each child is marked populated before `of_i2c_register_device` builds board info and calls `i2c_new_client_device`; on failure the populated flag is cleared.
- `of_i2c_get_board_info` parses ten-bit, own-slave, host-notify, and wakeup-source markers into I2C client flags.
- Dynamic add notifications locate the parent adapter, mark the new node populated, clear `FWNODE_FLAG_NOT_DEVICE`, and create the client.
- Dynamic remove notifications find the client by OF node, unregister it, and drop the lookup reference.

## Dependencies

- OF core APIs for aliases, child iteration, node flags, reconfiguration data, and compatible matching.
- I2C core APIs from `i2c-core.h` and public I2C APIs for client creation and unregister.
- Device-tree I2C binding constants such as `I2C_TEN_BIT_ADDRESS` and `I2C_OWN_SLAVE_ADDRESS`.
- Sysfs string comparison for matching manually instantiated clients.

## Integration Points

- Called from adapter registration in `i2c-core-base.c` before ACPI and static-board scans finish.
- Dynamic notifiers are installed by I2C core initialization when OF dynamic support is enabled.
- Client drivers use `i2c_of_match_device` indirectly through match-data helpers and driver probe paths.
- Slave-mode detection and prober code share the same `reg` flag conventions.

## Risks

- Missing or invalid `reg` properties prevent client creation.
- The code relies on `OF_POPULATED` for duplicate suppression; incorrect flag handling can either leak duplicate devices or skip needed registration.
- Sysfs-compatible fallback matching can bind devices without a real OF node, so driver data assumptions must be checked by callers.
- Dynamic OF removal must handle the case where the client has already been depopulated or was never meant for I2C.

## Test/Build Signals

- Build signal: requires `CONFIG_OF` paths and compiles with optional `CONFIG_OF_DYNAMIC`.
- Runtime signal: child nodes under an adapter become I2C client devices with correct address, ten-bit, slave, host-notify, and wake flags.
- Dynamic signal: overlay add/remove events create and unregister matching I2C clients.
- Failure signal: bad `reg` or modalias extraction logs `of_i2c` errors and leaves the node unpopulated.
