# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dmub_psr.h

## Purpose
- Defines the DMUB PSR object and its function-table interface for Panel Self Refresh control.
- Declares allocation and destruction APIs used by DC resource/setup code.

## Important APIs/Data Structures
- `struct dmub_psr` stores the DC context and pointer to `struct dmub_psr_funcs`.
- `struct dmub_psr_funcs` contains callbacks for copying settings, enabling/disabling, querying state, setting PSR level, forcing static entry, querying residency, setting sink vtotal, and setting power optimization flags.
- `dmub_psr_create()` and `dmub_psr_destroy()` manage object lifecycle.
- Function signatures expose `struct dc_link`, `struct psr_context`, `enum dc_psr_state`, and `enum psr_residency_mode`.

## Control Flow
- This header does not execute code; it defines the object vtable consumed by PSR manager code.
- Runtime flow begins after `dmub_psr_create()` installs the implementation table in `dmub_psr.c`.

## Dependencies
- Includes `dc_types.h` and `dmub_cmd.h` for PSR state, context, residency mode, command, and firmware-related types.
- Forward-declares `struct dc_link` and `struct dmub_psr_funcs`.

## Integration Points
- Provides the interface between generic DC PSR policy and DMUB firmware command implementation.
- The callback table allows higher-level code to avoid direct knowledge of command-ring and GPINT details.

## Risks
- Callback ordering and semantics are implicit; callers must copy settings and set version before enabling PSR.
- The object holds only a raw DC context pointer, so lifecycle must ensure the context outlives the PSR object.

## Test/Build Signals
- Compile success validates callback signatures against all PSR callers.
- Runtime validation comes from successful PSR object creation and correct operation of each callback in the installed function table.
