# Research: sources/linux/include/linux/soc/cirrus/ep93xx.h

## Purpose
Defines Cirrus EP93xx SoC model/revision identifiers and an auxiliary-device wrapper for sharing EP93xx regmaps with child drivers.

## Important APIs/Data Structures
`enum ep93xx_soc_model` identifies EP9301, EP9307, and EP9312. Revision constants cover D0 through E2. `struct ep93xx_regmap_adev` embeds an auxiliary device and stores a regmap, MMIO base, spinlock pointer, and locked write/update callbacks. `to_ep93xx_regmap_adev()` converts from auxiliary device to wrapper.

## Control Flow
The parent system-controller driver creates auxiliary devices carrying regmap access state. Child drivers retrieve the wrapper and update shared registers through the serialized callbacks.

## Dependencies
Depends on auxiliary bus, regmap, spinlock, container macros, compiler annotations, and MMIO types.

## Integration Points
Connects the EP93xx SoC/system-controller driver to auxiliary child devices that need coordinated register access.

## Risks
Bypassing the callbacks can race shared register updates. Consumers need proper spinlock definitions despite the local forward declaration style.

## Test/Build Signals
Build signals are auxiliary-bus child drivers compiling. Runtime signals include valid wrapper data and race-free shared register writes under concurrent users.
