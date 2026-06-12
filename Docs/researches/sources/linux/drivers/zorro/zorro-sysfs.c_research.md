# Research: sources/linux/drivers/zorro/zorro-sysfs.c

## Purpose
Defines sysfs attributes and a binary config file for each Zorro device.

## Important APIs/data structures
Important objects are generated read-only attributes `id`, `type`, `slotaddr`, `slotsize`, explicit attributes `serial`, `resource`, `modalias`, binary attribute `config`, and exported `zorro_device_attribute_groups`.

## Control flow
Attribute show functions convert fields from `struct zorro_dev` to text. The `config` binary attribute synthesizes a `struct ConfigDev` and serves it through `memory_read_from_buffer`. The attribute group is attached to devices by `zorro_bus_type`.

## Dependencies
Depends on sysfs/device attribute APIs, byte-order conversion, `struct zorro_dev`, Amiga `ConfigDev`, and resource helper macros from the Zorro public API.

## Integration points
Provides modern device discovery under `/sys/bus/zorro/devices/...` and feeds bus-level `dev_groups` from `zorro-driver.c`.

## Risks
Field formatting is part of userspace ABI. The binary config record must preserve legacy Amiga layout and endianness. Resource output assumes the device resource was initialized by `zorro.c`.

## Test/build signals
Build signal is `CONFIG_ZORRO`. Runtime signals are expected sysfs files per Zorro device and correct modalias values for module loading.
