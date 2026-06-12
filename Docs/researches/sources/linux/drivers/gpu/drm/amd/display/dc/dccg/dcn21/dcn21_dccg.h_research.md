# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn21/dcn21_dccg.h

## Purpose

`dcn21_dccg.h` declares the DCN21 DCCG constructor for generation-specific resource initialization.

## Important APIs/Data Structures

- `dccg21_create()` accepts a DC context and common DCCG register/shift/mask tables, returning a `struct dccg *`.
- It uses the common DCCG metadata structures defined outside this small header.

## Control Flow

The header has no executable flow. It exposes the constructor used to instantiate the DCN21 function table and register metadata at resource construction time.

## Dependencies

The declaration requires visible definitions of `struct dc_context`, `struct dccg_registers`, `struct dccg_shift`, `struct dccg_mask`, and `struct dccg` from included common DCCG headers in callers or implementation.

## Integration Points

The resource layer for DCN21 includes this header to create a DCCG object that can be accessed through generic `struct dccg_funcs` operations.

## Risks

- Like the DCN201 header, this file relies on include ordering for common DCCG types.
- If the constructor signature changes, resource construction and implementation must be updated together.

## Test/Build Signals

Build validation comes from resource code compiling and linking against `dcn21_dccg.c`. Runtime validation is successful DCCG creation and function dispatch on DCN21 hardware.
