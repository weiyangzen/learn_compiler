# Research: sources/linux/sound/soc/sdca/sdca_class.h

## Purpose
This internal header defines the shared state used by the SDCA SoundWire class driver and the SDCA class-function auxiliary driver.

## Important APIs/Data Structures
`struct sdca_class_drv` holds the parent device, device-level regmap, SoundWire slave pointer, parsed function array, interrupt info, regmap and initialization mutexes, boot work item, attach completion, and `attached` flag.

## Control Flow
The header has no executable flow, but its fields describe the flow between files: `sdca_class.c` allocates and owns this object, while `sdca_class_function.c` reads it through the auxiliary device parent to share the SoundWire regmap lock, serialized function initialization, and device-wide IRQ state.

## Dependencies
It depends on Linux completion, mutex, and workqueue types, plus forward declarations for `device`, `regmap`, `sdw_slave`, and SDCA function data.

## Integration Points
`boot_work` is queued by the class driver to register function devices. `init_lock` serializes class-function boot/resume paths. `irq_info` is allocated once by the class driver and consumed by all function drivers.

## Risks
The struct is private but shared across compilation units; changes require coordinated updates to both class and class-function code. Lock ordering between `regmap_lock` and `init_lock` must remain consistent.

## Test/Build Signals
Compile coverage is the primary signal. Runtime signals are successful parent-to-child drvdata lookup, serialized function boot, and no races during SoundWire detach/reattach or runtime resume.
