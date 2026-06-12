# Research: sources/linux/sound/soc/sdca/sdca_class.c

## Purpose
This file implements the generic SoundWire SDCA class driver. It binds selected SoundWire devices, waits for attachment, creates a device-level SDCA regmap, allocates the shared SDCA IRQ controller, registers auxiliary devices for each SDCA function, and handles system/runtime PM for the parent SoundWire slave.

## Important APIs/Data Structures
`struct sdca_class_drv` is the parent driver state and stores the SoundWire slave, device regmap, function data array, shared IRQ state, locks, boot work, and attach completion. `class_sdw_ops` supplies SoundWire `read_prop` and `update_status` callbacks. `class_dev_regmap_config` defines an 8-bit, 32-bit-addressed device-level regmap over SoundWire with Maple caching and custom lock hooks.

The driver uses exported SDCA helpers: `sdca_lookup_swft()`, `sdca_irq_allocate()`, `sdca_dev_register_functions()`, and `sdca_dev_unregister_functions()`.

## Control Flow
`class_sdw_probe()` looks up SWFT firmware data, allocates driver state and one `sdca_function_data` entry per discovered function, initializes locks/work/completion, creates the SoundWire regmap, puts it into cache-only mode, enables runtime PM, and queues `class_boot_work()`.

`class_boot_work()` waits up to five seconds for SoundWire attach, enables real regmap access, allocates the regmap IRQ chip, registers all SDCA function auxiliary devices, and installs cleanup to unregister functions before IRQ state disappears. SoundWire status updates toggle `drv->attached` and complete or reinitialize the attach completion.

System suspend disables the SoundWire IRQ and force-suspends runtime PM; resume force-resumes and reenables the IRQ. Runtime suspend switches the device regmap to cache-only; runtime resume waits for attach, marks cache dirty, and syncs cached state back to hardware.

## Dependencies
The file depends on SoundWire core, SoundWire register definitions, regmap SoundWire support, runtime PM, the auxiliary function-device library, and SDCA IRQ support. Its device ID table matches Cirrus Logic MIPI manufacturer ID `0x01FA` with part IDs `0x4245`, `0x4249`, and `0x4747`.

## Integration Points
The class driver is the parent for `sdca_class_function.c`: after auxiliary devices are registered, class-function drivers retrieve `sdca_class_drv` from the parent device. It imports the `SND_SOC_SDCA` namespace and exports no symbols itself. It relies on earlier SoundWire/SDCA enumeration to have populated `sdw->sdca_data.num_functions` and descriptors.

## Risks
Deferred boot depends on attach completion; attach timing failures abort function registration. Runtime PM cache-only transitions must stay synchronized with SoundWire bus availability. `class_boot_work()` uses devm cleanup ordering to ensure function devices are removed before IRQ destruction; changing that order risks dangling IRQ data in child drivers.

## Test/Build Signals
Build with `CONFIG_SND_SOC_SDCA_CLASS`, `SOUNDWIRE`, `REGMAP_SOUNDWIRE`, and IRQ dependencies. Runtime signals include matching the SoundWire IDs, attach/detach debug logs, successful `sdca-device` regmap creation, IRQ chip registration, auxiliary function devices appearing, and clean suspend/resume with cache sync.
