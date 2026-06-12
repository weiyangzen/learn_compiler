# Research: sources/linux/drivers/iio/temperature/iqs620at-temp.c

## Purpose
`iqs620at-temp.c` is a small platform IIO driver exposing the temperature function of the Azoteq IQS620AT MFD device.

## Important APIs/Data Structures
The driver uses the parent `struct iqs62x_core` as its backing data, stored as IIO driver data. `iqs620_temp_channels` defines one `IIO_TEMP` channel with raw, scale, and offset attributes. `iqs620_temp_info` supplies `read_raw`.

## Control Flow
Probe obtains the parent MFD core from the parent device, allocates an IIO device with no private storage, stores the core pointer, sets direct-mode channel metadata, names the IIO device from the parent descriptor, and registers it. Raw reads use `regmap_raw_read()` of `IQS620_TEMP_UI_OUT` into a little-endian 16-bit value. Scale returns `1000`; offset depends on hardware revision, using `-100` before V3 and `-40` for V3 and later.

## Dependencies
The driver depends on the IQS62X MFD core, parent regmap, platform bus, and IIO core. Kconfig allows build when `MFD_IQS62X` or `COMPILE_TEST` is available.

## Integration Points
It binds as platform driver `iqs620at-temp` and module alias `platform:iqs620at-temp`. The MFD parent is responsible for instantiating it and providing regmap/hardware revision information.

## Risks
There is no local locking; it relies on parent regmap synchronization. Offset correctness depends on `hw_num` matching the hardware revision. The scale/offset ABI must be interpreted according to IIO temperature conversion rules.

## Test/Build Signals
Build should pass with the MFD dependency. Runtime validation includes MFD child creation, successful raw reads from register `0x1A`, correct offset selection across hardware revisions, and IIO registration under the parent-provided device name.
