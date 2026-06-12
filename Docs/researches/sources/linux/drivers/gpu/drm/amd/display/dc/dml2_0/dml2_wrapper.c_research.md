# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_wrapper.c

## Purpose
This file provides the non-FPU-facing DML2 wrapper lifecycle and validation dispatch. It allocates, initializes, validates, destroys, and reinitializes `struct dml2_context`, while selecting between DML2.0 and DML2.1 paths.

## Important APIs and data structures
- `dml2_allocate_memory()` allocates a zeroed `struct dml2_context`.
- `dml2_create()`, `dml2_destroy()`, and `dml2_reinit()` manage context lifecycle.
- `dml2_validate()` applies debug options and dispatches to DML2.1, DML2.0 validate-only, or DML2.0 validate-and-build-resource paths.
- Internal `dml2_init()` stores configuration, maps DCN version to `dml_project_id`, and initializes IP/SOC/state tables.

## Control flow
Creation first checks whether DML2.1 is requested and supported for DCN 4.01 or newer. If not, it allocates a DML2.0 context and calls `dml2_init()`. Initialization copies config, selects the DML project from `in_dc->ctx->dce_version`, then calls `initialize_dml2_ip_params()`, `initialize_dml2_soc_bbox()`, and `initialize_dml2_soc_states()`. Validation returns false for null context, applies debug overrides, delegates DML2.1 contexts, and otherwise chooses validate-only for non-programming modes or full resource build for `DC_VALIDATE_MODE_AND_PROGRAMMING`.

## Dependencies
It includes internal DML2 types, wrapper headers, DML2.1 headers, and `dc_fpu.h`. It uses `vzalloc()`/`vfree()` behind `DC_RUN_WITH_PREEMPTION_ENABLED()` and calls into FPU-side implementation functions declared in `dml2_wrapper_fpu.h`.

## Integration points
DC state creation/free paths use `dml2_create()` and `dml2_destroy()`. Display validation calls `dml2_validate()`. Reinitialization is used when DC configuration or bounding-box inputs change. DML2.1 integration is transparent through architecture checks and debug flags.

## Risks
- DML2.1 selection depends on both `in_dc->debug.using_dml21` and DCN version; incorrect flags route validation to the wrong engine.
- `dml2_destroy()` calls `dml21_destroy()` but still frees the context afterward, so DML2.1 destroy must not free the same allocation incompatibly.
- Context initialization assumes `config` and `in_dc` substructures are valid.

## Test/build signals
Build signals include successful linkage with both DML2.0 and DML2.1 wrapper objects. Runtime signals are successful context allocation, correct project selection per DCN version, and validation dispatch matching validate mode.
