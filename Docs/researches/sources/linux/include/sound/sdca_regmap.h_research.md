# Research: sources/linux/include/sound/sdca_regmap.h

## Purpose
This header declares SDCA-specific regmap policy helpers. It lets SDCA function metadata decide which generated registers are readable, writable, volatile, deferrable, multi-byte-qualified, constant-backed, and initialized by defaults.

## Important APIs and Data Structures
The primary predicates are `sdca_regmap_readable()`, `sdca_regmap_writeable()`, `sdca_regmap_volatile()`, and `sdca_regmap_deferrable()`. `sdca_regmap_mbq_size()` reports multi-byte quantity sizing for a register. Constant/default support is exposed through `sdca_regmap_count_constants()`, `sdca_regmap_populate_constants()`, `sdca_regmap_write_defaults()`, and `sdca_regmap_write_init()`.

## Control Flow
After `sdca_function_data` has been parsed, regmap configuration can query each SDCA register against parsed control metadata. Constant values can be counted and populated into a `reg_default` array, then default and initialization writes can be pushed through a function regmap during setup.

## Dependencies
The header depends on Linux device objects, regmap, regmap defaults, and SDCA parsed function/control data. It is conceptually downstream of `sdca_function.h` and upstream of SDCA component initialization.

## Integration Points
It connects SDCA control descriptors with generic regmap caching and access validation. The initialization helpers also connect parser output with hardware startup sequencing by writing default and init-table values.

## Risks
Incorrect access predicates can cause regmap to cache volatile values, reject valid hardware accesses, or allow writes to read-only controls. Constant counting and population must agree exactly on array size. Initialization writes must respect SDCA access modes, deferrable controls, and device readiness.

## Test and Build Signals
Build signals include SDCA regmap users compiling against regmap and SDCA metadata. Runtime signals include valid regmap access checks, correct default register cache content, successful default/init writes, and no warnings for illegal reads or writes during SDCA component probe.
