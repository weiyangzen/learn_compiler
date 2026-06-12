# Research: sources/linux/drivers/pinctrl/pxa/pinctrl-pxa2xx.h

## Purpose
This header defines the shared data model and table-construction macros for Marvell PXA2xx pinctrl drivers. It is the contract between SoC-specific pin tables and the common PXA2xx implementation.

## Important APIs and Data Structures
Macros `PXA_FUNCTION()`, `PXA_PIN()`, `PXA_GPIO_PIN()`, `PXA_GPIO_ONLY_PIN()`, and `PXA_PINCTRL_PIN()` build static pin descriptions. `struct pxa_desc_function` stores a function name and encoded direction/alternate-function value. `struct pxa_desc_pin` pairs a pin descriptor with a sentinel-terminated function array. `struct pxa_pinctrl` stores runtime state, register-bank pointers, generated groups/functions, and the pinctrl device. The exported initializer prototype is `pxa2xx_pinctrl_init()`.

## Control Flow
The header has no runtime control flow. Its macro expansions create compound-literal function arrays terminated by an empty element, which the shared implementation later scans to build function and group tables.

## Dependencies
The header assumes pinctrl descriptor types and integer types are available through including source files. It depends on the shared implementation respecting the sentinel-terminated function arrays and the encoded `muxval` layout.

## Integration Points
PXA25x and PXA27x source files include this header to describe SoC pins. The shared implementation includes it to interpret those descriptions and expose `pxa2xx_pinctrl_init()`.

## Risks
`muxval` packs direction in bit 0 and alternate-function in upper bits, so macro misuse directly changes hardware programming. Compound-literal arrays have static storage duration in these file-scope initializers, which is required for the shared implementation to keep pointers. Missing sentinels would make scans run past the table, but the macros include them.

## Test and Build Signals
Build validation comes from compiling SoC tables that use every macro form. Runtime validation is indirect: generated function counts, group mappings, mux values, and GPIO-only pins should match the static descriptions.
