# Research: sources/linux/sound/soc/sdca/sdca_class_function.c

## Purpose
This file implements the auxiliary driver for individual SDCA class functions. Each bound function is parsed from DisCo data, exposed as an ASoC component with generated DAIs/controls/routes, bootstrapped through function reset/init/FDL/default writes, and integrated with SoundWire streams and power management.

## Important APIs/Data Structures
`struct class_function_drv` stores the function device, function regmap, parent `sdca_class_drv`, parsed `sdca_function_data`, and suspend state. Important callbacks are `class_function_probe()`, `class_function_boot()`, `class_function_sdw_add_peripheral()`, `class_function_component_probe()`, PM callbacks, and the auxiliary ID table for Smart Amp, Smart Mic, UAJ, HID, and RJ functions.

## Control Flow
Probe allocates driver/config structures, finds the matching function descriptor by type, parses the function, builds regmap defaults from DisCo constants, creates a SoundWire MBQ regmap, optionally installs `set_jack`, populates the component, enables runtime PM, boots the function, then registers the ASoC component. Boot serializes under the parent `init_lock`, reads Entity 0 function status, optionally resets and writes init tables, registers early FDL IRQs, waits for FDL completion, writes defaults, and clears function status. PCM `startup` applies constraints; `hw_params` adds the SoundWire slave to the stream and writes SDCA cluster/clock/usage controls; `hw_free` removes the SoundWire slave.

## Dependencies
The file depends on auxiliary bus, SoundWire stream APIs, regmap SoundWire MBQ, SDCA parser/regmap/ASoC/IRQ/FDL/jack helpers, runtime PM, and ASoC component/DAI registration.

## Integration Points
It consumes parent class drvdata from `sdca_class.c`, uses the parent device regmap for init writes and UMP buffers, shares `irq_info` across functions, and registers ASoC components used by machine drivers or generic SoundWire card logic.

## Risks
Function lookup matches by function type, so multiple functions of the same type may bind ambiguously. Comments note current support for only one unshared port per DAI. Suspend/resume ordering is delicate because early FDL IRQs are enabled before full IRQ enable and regcache sync.

## Test/Build Signals
Build requires `SND_SOC_SDCA_CLASS_FUNCTION` and `REGMAP_SOUNDWIRE_MBQ`. Runtime signals include parsed function logs, successful MBQ regmap creation, ASoC component registration with generated DAIs, FDL completion, SoundWire stream add/remove, jack callback registration, and cache sync after runtime resume.
