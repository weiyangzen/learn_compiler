# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_top/dml2_top_interfaces.c

## Purpose

This file implements the public DML2.1 top interface functions. It reports instance size, initializes a project-specific instance, and dispatches mode-support, mode-programming, and MCache-programming calls through the instance function table.

## Important APIs/Data Structures

- `dml2_get_instance_size_bytes` returns `sizeof(struct dml2_instance)`.
- `dml2_initialize_instance` chooses SOC15 initialization for DCN4-family project IDs.
- `dml2_check_mode_supported`, `dml2_build_mode_programming`, and `dml2_build_mcache_programming` validate that the relevant function pointer exists and then dispatch through `in_out->dml2_instance->funcs`.
- `struct dml2_instance` and the `*_in_out` parameter structs are defined in shared top/internal headers.

## Control Flow

- Initialization switches on `in_out->options.project_id`; supported DCN4 project IDs call `dml2_top_soc15_initialize_instance`.
- Operational calls are thin guards around the per-instance function table populated during initialization.
- Invalid projects or missing function pointers return false.

## Dependencies

- Includes `dml_top.h`, `dml2_internal_shared_types.h`, and `dml2_top_soc15.h`.
- Depends on SOC15 top code to implement the actual project initialization and programming logic.

## Integration Points

- External wrappers allocate memory using `dml2_get_instance_size_bytes`, initialize it through `dml2_initialize_instance`, then use the other exported top functions.
- SOC15 initialization writes the `struct dml2_top_funcs` table consumed by this file.

## Risks

- The dispatch functions assume `in_out` and `in_out->dml2_instance` are valid; they only guard the inner callback pointer.
- New project IDs must be added here as well as component factories or initialization will fail before component creation.
- A partially initialized instance with missing `funcs` entries will cause top calls to fail cleanly but without detailed diagnostics.

## Test/Build Signals

- Build signal: all public top symbols resolve for DML2.1 users.
- Initialization tests should cover every accepted project ID and `dml2_project_invalid`.
- Dispatch tests should verify false returns for missing callbacks and successful forwarding after SOC15 initialization.
