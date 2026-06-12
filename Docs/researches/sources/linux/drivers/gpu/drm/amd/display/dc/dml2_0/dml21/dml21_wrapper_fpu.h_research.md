# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_wrapper_fpu.h

## Purpose

`dml21_wrapper_fpu.h` declares the FPU-protected DML 2.1 wrapper operations: initialization, reinitialization, mode validation/programming, and mcache programming preparation.

## Important APIs/Data Structures

- `dml21_init()` initializes an allocated DML21 context with DC and configuration data.
- `dml21_reinit()` re-runs initialization for an existing context.
- `dml21_validate()` validates a `dc_state`; in programming mode it also builds hardware programming and populates DC bandwidth/resource state.
- `dml21_prepare_mcache_programming()` prepares HUBP mcache register programming for an already valid/programmed mode.

## Control Flow

The header has no executable control flow. Its comments document the intended validation split: non-programming validation calls mode-support logic, while `DC_VALIDATE_MODE_AND_PROGRAMMING` calls the full check-and-programming path.

## Dependencies

It includes OS and DML top-level SOC/display config type headers and forward-declares DC, DML2 configuration/context, and validation mode types. Implementations depend on floating-point capable DML top-level calls and must be invoked under DC FPU protection as documented in the header.

## Integration Points

These APIs are called by the non-FPU lifecycle wrapper and by DC validation/resource programming paths. They connect DC validation modes to DML2.1 mode support, mode programming, clock/watermark copyout, SubVP phantom handling, FAMS2 programming, and mcache register programming.

## Risks

The header explicitly states FPU protection requirements for initialization and implicitly for validation/programming calculations. Calling these functions without the expected DC FPU guard can violate kernel FPU usage rules.

`dml21_validate()` behavior depends on `enum dc_validate_mode`; callers expecting resources to be populated must use the programming mode, not support-only modes.

## Test/Build Signals

Build signals are successful compilation of FPU wrapper implementation and callers with DC validation mode definitions visible. Runtime signals should confirm support-only validation leaves resource programming untouched while programming validation updates clocks, watermarks, pipe registers, phantom state, FAMS2 state, and mcache data.
