# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_core_status.h

## Purpose
`ras_core_status.h` defines the small numeric status namespace shared by the RAS core files. It gives the RAS code stable status constants for success, unsupported operations, query/injection failures, fatal recovery, poison events, invalid banks, and GPU mode1 reset handling.

## Important APIs/Data Structures
There are no functions or structures. The important definitions are `RAS_CORE_OK`, `RAS_CORE_NOT_SUPPORTED`, `RAS_CORE_FAIL_ERROR_QUERY`, `RAS_CORE_FAIL_ERROR_INJECTION`, `RAS_CORE_FAIL_FATAL_RECOVERY`, `RAS_CORE_FAIL_POISON_CONSUMPTION`, `RAS_CORE_FAIL_POISON_CREATION`, `RAS_CORE_FAIL_NO_VALID_BANKS`, and `RAS_CORE_GPU_IN_MODE1_RESET`.

## Control Flow
The header has no runtime control flow. Its constants are consumed by implementation files as return/status values. In the listed files, `RAS_CORE_OK` is returned by successful adapter initialization, `RAS_CORE_NOT_SUPPORTED` is negated to represent unsupported callback paths, and `RAS_CORE_GPU_IN_MODE1_RESET` is used by event processing to identify reset-driven abort flow.

## Dependencies
This header is standalone behind an include guard and has no includes of its own.

## Integration Points
`ras_core.c`, `ras_process.c`, `ras_gfx.c`, `ras_mp1_v13_0.c`, `ras_umc_v12_0.c`, and `ras_cper.c` include or reference this status namespace through the RAS core include chain.

## Risks
The constants are positive values, while some call sites return negative forms such as `-RAS_CORE_NOT_SUPPORTED` and compare against `-RAS_CORE_GPU_IN_MODE1_RESET`. New code must preserve that convention or error comparisons will fail.

## Test/Build Signals
Compilation should catch duplicate definitions through the include guard. Behavioral tests should check callers that compare against negated constants, especially reset handling in `ras_process_handle_ras_event`.
