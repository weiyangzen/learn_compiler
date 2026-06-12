# Research: sources/linux/drivers/pinctrl/pinctrl-utils.h

## Purpose
This header declares common helper functions used by pin controller drivers for dynamic pinctrl map allocation, mux/config map insertion, config-list growth, and map cleanup.

## Important APIs and Data Structures
The header forward-declares `struct pinctrl_dev` and `struct pinctrl_map`, includes `linux/pinctrl/machine.h` for `enum pinctrl_map_type`, and exposes the five helper prototypes implemented in `pinctrl-utils.c`.

## Control Flow
The header has no executable control flow. It establishes the call contract: drivers pass pointer-to-pointer map storage plus `reserved_maps` and `num_maps` counters, or config storage plus `num_configs`, and eventually call `pinctrl_utils_free_map()` for cleanup.

## Dependencies
It depends on the public pinctrl machine mapping definitions and on the implementation file being linked when helper symbols are referenced. Include guards prevent duplicate declaration.

## Integration Points
It is included by generic and SoC-specific pinctrl drivers that use generic DT parsing or custom map construction. The main integration point is the `dt_free_map` callback in `struct pinctrl_ops`.

## Risks
Because the header exposes raw counter and pointer manipulation, callers can still misuse the helpers by passing uninitialized counters or freeing maps with the wrong `num_maps`. The API also leaves ownership of group/function strings with the caller.

## Test and Build Signals
Build signals are clean compilation of drivers including the header and successful GPL symbol linkage against `pinctrl-utils.c`. Runtime signals depend on the implementation: correct DT map parsing and freeing without memory diagnostics.
