# Research: sources/linux/include/linux/gpio/generic.h

## Purpose
This header defines the generic MMIO GPIO helper layer used by simple register-backed GPIO controllers.

## Important APIs/Data Structures
`struct gpio_generic_chip_config` describes the parent device, register width, data/set/clear/direction register addresses, and behavior flags. `struct gpio_generic_chip` embeds `struct gpio_chip`, MMIO read/write callbacks, register pointers, bit-order state, unreadable direction state, a raw spinlock, and shadow data/direction fields. Flags describe endianness, unreadable registers, output/input-only chips, pinctrl backend use, and whether the set register stores output values.

## Control Flow
A driver fills the config and calls `gpio_generic_chip_init()`, which sets up the embedded `gpio_chip` callbacks according to the register layout. Inline wrappers call the embedded set and read/write callbacks with `WARN_ON()` guards. Lock macros and lock guards protect shadow register updates.

## Dependencies
The file depends on gpiolib provider definitions, bit helpers, container macros, errno, cleanup lock guards, raw spinlocks, MMIO pointer types, and optional pinctrl behavior selected by flags.

## Integration Points
Simple platform GPIO drivers can embed `gpio_generic_chip` instead of hand-writing all direction/value callbacks. Other drivers may use `gpio_generic_chip_set()` when direction code must safely set output values without directly reaching into gpio-mmio internals.

## Risks
Incorrect register flag combinations can invert direction semantics or corrupt shadow state. Unreadable set/direction registers require shadow state to remain synchronized with hardware. Locking must be used around read-modify-write sequences.

## Test/Build Signals
Build signals are compile coverage of GPIO generic helpers and lock-guard macros. Runtime signals include correct direction/value transitions, endian behavior, shadow state after set/clear operations, and no warnings from missing callback pointers.
