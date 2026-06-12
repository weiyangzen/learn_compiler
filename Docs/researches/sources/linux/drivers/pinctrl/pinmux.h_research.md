# Research: sources/linux/drivers/pinctrl/pinmux.h

## Purpose
This internal header defines the interface between the pinctrl core and the pinmux implementation. It also provides no-op stubs when `CONFIG_PINMUX` or related optional features are disabled.

## Important APIs and Data Structures
The header declares pinmux validation, GPIO arbitration, map conversion, setting lifecycle, debugfs display, and generic function helper APIs. It forward-declares `struct pinctrl_dev`, `struct pinctrl_gpio_range`, `struct pinctrl_map`, `struct pinctrl_setting`, `struct dentry`, and `struct seq_file`. Under `CONFIG_GENERIC_PINMUX_FUNCTIONS`, it defines `struct function_desc`, pairing a `struct pinfunction` with driver-private data.

## Control Flow
The header itself has no runtime control flow. Compile-time flow is controlled by `CONFIG_PINMUX`, `CONFIG_DEBUG_FS`, and `CONFIG_GENERIC_PINMUX_FUNCTIONS`, selecting either real declarations or inline stubs that return success/no-op defaults.

## Dependencies
It depends on Linux types and pinctrl core-visible structures supplied by implementation files. Generic function declarations depend on the public `struct pinfunction` type being available where the header is included through surrounding pinctrl headers.

## Integration Points
The pinctrl core includes this header to call pinmux support without scattering configuration guards through core code. Drivers using generic pinmux function storage indirectly depend on these declarations through the pinmux implementation and exported symbols.

## Risks
The stub behavior intentionally makes pinmux-disabled builds permissive, for example treating pins as GPIO-usable and returning success for map conversion. That is correct for compiled-out functionality but can hide missing configuration in tests that do not enable `CONFIG_PINMUX`. Generic helper declarations are only available under the matching Kconfig symbol.

## Test and Build Signals
Build coverage should include `CONFIG_PINMUX=y`, `CONFIG_PINMUX=n`, debugfs enabled/disabled, and generic function helpers enabled/disabled. Successful core compilation in all combinations is the key signal for this header.
