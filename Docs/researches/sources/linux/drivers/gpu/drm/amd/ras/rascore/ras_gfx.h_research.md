# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_gfx.h

## Purpose
`ras_gfx.h` defines the generic GFX RAS abstraction used by the RAS core. It separates version-independent callers from version-specific subblock translation logic.

## Important APIs/Data Structures
`struct ras_gfx_ip_func` contains the `get_ta_subblock` callback. `struct ras_gfx` stores the configured GFX IP version and selected ops pointer. Declared APIs are `ras_gfx_hw_init()`, `ras_gfx_hw_fini()`, and `ras_gfx_get_ta_subblock()`.

## Control Flow
The header defines no flow itself. Runtime flow is: core initializes GFX, the adapter stores a versioned ops table, and PSP/TA error injection asks the adapter to validate and translate subblocks.

## Dependencies
It relies on `struct ras_core_context` being visible through including code. The implementation includes `ras_gfx_v9_0.h` for the concrete ops table.

## Integration Points
`ras_core.c` owns init/fini, `ras_gfx.c` implements this interface, `ras_gfx_v9_0.c` provides the v9 ops, and `ras_psp.c` calls the translation helper.

## Risks
The callback table has only one operation, so any future GFX RAS behavior must extend both this generic interface and every versioned implementation. Callers must not invoke the helper before successful init.

## Test/Build Signals
Compile checks should verify callback signatures match the v9 implementation. Unit-style tests can mock `ras_gfx_ip_func` to verify dispatch and error propagation.
