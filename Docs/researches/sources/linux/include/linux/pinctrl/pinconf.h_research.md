# Research: sources/linux/include/linux/pinctrl/pinconf.h

## Purpose
Declares the pin configuration operations vtable implemented by pin controller drivers that can read or apply electrical and mode configuration.

## Important APIs/Data Structures
`struct pinconf_ops` contains callbacks for per-pin and per-group get/set operations, plus optional debugfs display hooks. Under `CONFIG_GENERIC_PINCONF`, `is_generic` marks drivers using the generic parameter interface.

## Control Flow
The pinctrl core calls `pin_config_get()` or `pin_config_set()` for individual pins and group variants for grouped pins. Debugfs paths call the optional display hooks to print per-pin, per-group, or config-specific state.

## Dependencies
Includes `linux/types.h`; forward-declares `struct pinctrl_dev` and `struct seq_file`.

## Integration Points
Referenced from `struct pinctrl_desc` as `confops`. It pairs with generic packed configs from `pinconf-generic.h` and with driver-specific hardware state.

## Risks
Callback error semantics matter: unavailable configs should return `-ENOTSUPP`, while available-but-disabled configs should return `-EINVAL`. Missing or inconsistent group implementations can make DT-derived configuration silently incomplete.

## Test/Build Signals
Compile pinctrl drivers with and without `CONFIG_GENERIC_PINCONF`. Runtime validation should cover pin and group get/set paths plus debugfs decoding for driver-specific parameters.
