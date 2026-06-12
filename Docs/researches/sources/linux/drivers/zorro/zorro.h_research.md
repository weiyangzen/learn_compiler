# Research: sources/linux/drivers/zorro/zorro.h

## Purpose
Local header connecting Zorro bus implementation files.

## Important APIs/data structures
Declares exported local objects `zorro_bus_type`, `zorro_device_attribute_groups`, and `zorro_name_device` or an inline no-op depending on `CONFIG_ZORRO_NAMES`.

## Control flow
There is no runtime flow in the header; it selects whether naming calls compile to the real init-time lookup or an empty inline helper.

## Dependencies
Depends on the public Zorro device type and `CONFIG_ZORRO_NAMES`.

## Integration points
Included by `zorro.c`, `zorro-driver.c`, `zorro-sysfs.c`, and `names.c` to share bus, sysfs, and naming hooks without exposing them globally.

## Risks
The conditional no-op means callers must not rely on names being populated when `CONFIG_ZORRO_NAMES` is off. Mismatched declarations would cause link errors between bus and sysfs code.

## Test/build signals
Compile success across `CONFIG_ZORRO_NAMES=y/n` is the key signal.
