# Research: sources/linux/drivers/pinctrl/nuvoton/pinctrl-ma35.h

## Purpose
This header defines the shared contract between MA35-family SoC pin-table files and the common MA35 pinctrl implementation. It describes per-pin mux metadata, the SoC information block, table-construction macros, and the probe/power-management functions exported by `pinctrl-ma35.c`.

## Important APIs and Data Structures
- `struct ma35_mux_desc`: one mux option for a pin, containing a human-readable mux `name` and hardware `muxval`.
- `struct ma35_pin_data`: per-pin private data attached to `struct pinctrl_pin_desc.drv_data`, containing MFP register `offset`, field `shift`, and a null-terminated array of `ma35_mux_desc` entries.
- `struct ma35_pinctrl_soc_info`: SoC-level data passed to the common probe path, containing pin descriptors, pin count, and `get_pin_num()` callback used to convert parsed register fields into global pin numbers.
- `MA35_PIN(num, n, o, s, ...)`: macro that builds a `struct pinctrl_pin_desc` with `.number`, `.name`, and compound-literal `ma35_pin_data`. The variadic mux list is terminated with an empty descriptor.
- `MA35_MUX(_val, _name)`: macro for creating `struct ma35_mux_desc` entries.
- `ma35_pinctrl_probe()`: common platform probe entry for SoC-specific drivers.
- `ma35_pinctrl_suspend()` and `ma35_pinctrl_resume()`: common PM callbacks that force pinctrl sleep/default states.

## Control Flow
SoC-specific files include this header and use `MA35_PIN()` plus `MA35_MUX()` to create a pin descriptor table. They then populate `struct ma35_pinctrl_soc_info` and pass it to `ma35_pinctrl_probe()` from their platform-driver probe function.

The common driver later reads `drv_data` from the pin descriptors as static SoC metadata and uses `get_pin_num()` while parsing device-tree `nuvoton,pins` triples.

## Dependencies
- Includes Linux generic pinconf and pinmux headers for pinctrl data types.
- Includes `<linux/platform_device.h>` for the probe declaration.
- The macros rely on compound literals, so the generated pin data and mux arrays have static storage duration when used in file-scope initializer contexts, as in the MA35D1 table.

## Integration Points
- Directly shared by `pinctrl-ma35.c` and `pinctrl-ma35d1.c`.
- Provides the stable interface for adding more MA35-family SoC pin tables without changing the common implementation.
- The `drv_data` layout is an internal integration point between pin descriptors and future code that may inspect available mux names/values.

## Risks
- `struct ma35_mux_desc *muxes` and `struct ma35_pin_data` are not `const`, even though SoC tables are static metadata. Accidental mutation would affect global pin description state.
- `MA35_PIN()` depends on being used in static initializer context. Using it in block scope would change compound-literal lifetime and could create dangling `drv_data` pointers.
- The header does not enforce that mux arrays include a GPIO mux or that mux values fit the 4-bit MFP field used by the common driver.
- `get_pin_num()` must match the SoC's MFP register layout. A wrong implementation corrupts group pin lists during DT parsing.

## Test and Build Signals
- Build coverage comes from compiling `pinctrl-ma35.c` with at least one SoC table using `MA35_PIN()` and `MA35_MUX()`.
- Static review should verify every SoC table's `get_pin_num()` matches its MFP offset and shift formula.
- Runtime confidence comes from successful `ma35_pinctrl_probe()` using the SoC info and correct pin names appearing in pinctrl debug output.
