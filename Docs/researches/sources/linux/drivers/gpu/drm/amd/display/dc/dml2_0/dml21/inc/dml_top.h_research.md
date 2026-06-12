# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml_top.h

## Purpose

`dml_top.h` declares the top-level DML2 library interface. It exposes instance sizing, instance initialization, mode support checking, full mode programming, and mcache programming entry points.

## Important APIs/Data Structures

- `dml2_get_instance_size_bytes()` reports the allocation size required for a DML instance.
- `dml2_initialize_instance()` initializes caller-owned DML instance storage with options, SOC bounding box, IP caps, and related setup.
- `dml2_check_mode_supported()` determines whether an input mode is supported without returning full programming.
- `dml2_build_mode_programming()` computes optimized programming, minimum clocks, DCHUB register values, ODM/MPCC metadata, and related results.
- `dml2_build_mcache_programming()` computes per-pipe mcache register programming after successful mode programming and mcache allocation.

## Control Flow

The header has no executable control flow. It includes `dml_top_types.h` and declares the public top-level API consumed by DML21 wrapper code.

## Dependencies

It depends on `dml_top_types.h` for the `*_in_out` parameter structures used by each API. Implementations behind these declarations depend on initialized DML instance storage and valid display/SOC/IP input structures.

## Integration Points

`dml21_wrapper.c` calls `dml2_initialize_instance()` after copying contexts. `dml21_wrapper_fpu.c` calls initialization, support checking, mode programming, and mcache programming as the core DML21 validation flow. The APIs form the boundary between wrapper/driver code and the DML2 calculation engine.

## Risks

The API uses caller-owned in/out structs. Callers must zero and populate them correctly, keep the `dml2_instance` pointer valid, and preserve the display configuration and programming buffers for the duration of the call.

`dml2_build_mcache_programming()` assumes a valid mode and prior mcache allocation from mode programming. Calling it out of sequence can produce invalid pipe mcache registers.

## Test/Build Signals

Build signals include successful link of every declared top-level symbol. Runtime signals should include instance initialization with native and external SOC/IP data, support-only checks that do not require programming buffers, full programming that populates clocks/registers, and mcache programming that only runs after successful mode programming.
