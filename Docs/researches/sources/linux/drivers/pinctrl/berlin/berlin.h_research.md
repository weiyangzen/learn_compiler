# Research: sources/linux/drivers/pinctrl/berlin/berlin.h

## Purpose
This header defines the shared descriptor contract between Berlin SoC-specific table files and the common Berlin pinctrl core. It also declares the two probe helpers used by the platform drivers.

## Important APIs/Data Structures
`struct berlin_desc_function` holds a function name and mux value. `struct berlin_desc_group` holds a group name, register offset, field width, lsb, and a null-terminated function list. `struct berlin_pinctrl_desc` wraps a group array and count. `BERLIN_PINCTRL_GROUP()` and `BERLIN_PINCTRL_FUNCTION()` build descriptor literals, and `BERLIN_PINCTRL_FUNCTION_UNKNOWN` emits an empty function entry.

## Control Flow
The header itself has no runtime flow. At compile time, SoC files use the macros to build static descriptor arrays. At runtime, `berlin.c` walks each group's function list until the `{ }` terminator inserted by `BERLIN_PINCTRL_GROUP()`, then programs mux values using the stored offset/width/lsb data.

## Dependencies
This header assumes `struct platform_device` and `struct regmap` are visible to includers through their source includes. It is coupled to `berlin.c`'s interpretation of descriptor fields and to every Berlin SoC table file.

## Integration Points
Descriptor files include this header to define group/function data and call `berlin_pinctrl_probe()` or `berlin_pinctrl_probe_regmap()`. The common core consumes the structs and macros directly.

## Risks
The macro stores compound-literal function arrays in static initializers, so users must preserve the null terminator behavior. Field widths and lsb values are small `u8`s; values outside that range would truncate. The `UNKNOWN` macro is an empty descriptor, not a named placeholder, so it only works where the common walker can treat it as a terminator or skipped slot.

## Test/Build Signals
Compilation of all Berlin descriptor files validates the macro contract. Runtime validation is indirect: if the header contract is correct, common core function discovery terminates properly and pinctrl group/function names match descriptor expectations.
