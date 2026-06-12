# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dmub_abm.h

## Purpose
- Declares the DMUB ABM factory and destroy APIs used by DC resource construction.
- Provides a small public interface for creating a generic `struct abm` backed by DCE ABM register metadata and DMUB firmware commands.

## Important APIs/Data Structures
- `dmub_abm_create()` accepts `struct dc_context`, ABM register table, shift table, and mask table, then returns a generic `struct abm`.
- `dmub_abm_destroy()` releases the allocated ABM object and clears the caller pointer.
- Forward declarations are supplied through included DCE ABM and DC context headers rather than defining new structures in this header.

## Control Flow
- This header has no runtime execution.
- Control flow starts when a resource builder calls `dmub_abm_create()`, then continues through the `abm_funcs` table installed by `dmub_abm.c`.

## Dependencies
- Includes `dce_abm.h`, which defines `struct dce_abm_registers`, `struct dce_abm_shift`, `struct dce_abm_mask`, and the base ABM object shape.
- Depends on DC allocation and lifecycle conventions implemented by the C file.

## Integration Points
- Used by generation-specific display resource code to instantiate DMUB-backed ABM.
- Connects higher-level ABM users to the LCD-specific DMUB command implementation without exposing those details here.

## Risks
- The create API requires register metadata pointers to outlive the ABM object.
- Callers receive a generic `struct abm`, so incorrect construction is not detected until function pointers or register accesses are used.

## Test/Build Signals
- Compile success verifies the factory signature matches resource builder expectations.
- Runtime validation is through successful ABM object creation, use of the function table, and clean destroy on driver teardown.
