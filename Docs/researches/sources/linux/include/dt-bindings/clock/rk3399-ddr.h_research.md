# Research: sources/linux/include/dt-bindings/clock/rk3399-ddr.h

## Purpose
`sources/linux/include/dt-bindings/clock/rk3399-ddr.h` is the Devicetree clock binding header for Rockchip RK3399 DDR timing binding. Its job is to publish stable symbolic IDs for the DDR3 rate/timing selector namespace, so board descriptions and clock-provider code can agree on integer clock specifiers without embedding raw numbers.

## Important APIs/data structures
The public API is the set of `#define` constants in the header. The header declares 23 preprocessor constants; 22 carry literal numeric IDs with range `0..21`. Representative exported symbols include `DDR3_800D`, `DDR3_800E`, `DDR3_1066E`, `DDR3_1066F`, `DDR3_1600J`, `DDR3_1600K`, `DDR3_1866J`, `DDR3_2133M`, `DDR3_2133N`, `DDR3_DEFAULT`. Header guard `DT_BINDINGS_DDR_H` protects the exported namespace. The file is organized by sections such as `DDR3-800 (5-5-5)`, `DDR3-800 (6-6-6)`, `DDR3-1066 (6-6-6)`, `DDR3-1066 (7-7-7)`, `DDR3-1066 (8-8-8)`, `DDR3-1333 (7-7-7)`, `DDR3-1333 (8-8-8)`, `DDR3-1333 (9-9-9)`, and 14 more. Dominant macro families are `DDR3`, `DT`, which map to clock-type or block-name prefixes rather than C objects.

## Control flow
There is no executable control flow. Selection happens when a consumer uses one of the DDR3 timing constants, from `DDR3_800D` through `DDR3_DEFAULT`, as an integer token in firmware-facing configuration data.

## Dependencies
It has no `#include` dependencies. The only language dependency is the C preprocessor, and the file defines no structs, functions, or inline helpers. The prefixes `PLL`, `ARMCLK`, `ACLK`, `HCLK`, `PCLK`, `SCLK`, `DCLK`, and related block names encode Rockchip CRU clock classes and bus domains.

## Integration points
The integration contract is the `clocks = <&provider ID>` style Devicetree specifier, plus any in-kernel provider arrays that use the same IDs when registering clocks. The relevant provider role is firmware or memory controller consumers. Count or sentinel macros, when present, bound provider tables and are useful for allocation and validation.

## Risks
The main risk is semantic drift between the timing names, their comments, and the firmware table that interprets the integer values. Re-numbering any value would silently change board memory training behavior; adding a value should preserve existing IDs and append a new token. Another risk is name-level ambiguity: many symbols differ only by bus prefix, instance number, or source/frac/mux suffix, so reviewers need to check the exact macro rather than the peripheral family alone.

## Test/build signals
This header is validated mostly by compilation of DTS/DTSI files and clock-provider C code that include it. Useful signals are preprocessor success, dt-binding checks that accept the clock specifier cell values, and boot/runtime logs showing consumers can acquire their named clocks without `-ENOENT` or invalid-index failures. For research purposes, the file is self-contained and can be syntax-checked by confirming all exported IDs remain unique within the intended namespace or intentionally banked where documented.
