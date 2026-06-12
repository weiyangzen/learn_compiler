# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_ipp.c

## Purpose
This file implements construction and destruction for DCN input pixel processor objects. It does not program IPP hardware directly; it binds register tables and the minimal function table.

## Important APIs/Data Structures
The exported constructors are `dcn10_ipp_construct()` and `dcn20_ipp_construct()`. Both initialize `struct dcn10_ipp`, whose base is `struct input_pixel_processor`. The local `dcn10_ipp_destroy()` frees the wrapper and clears the caller's pointer. Function tables are `dcn10_ipp_funcs` and `dcn20_ipp_funcs`.

## Control Flow
Destruction converts the base pointer with `TO_DCN10_IPP()`, frees the container with `kfree()`, and nulls the pointer. Each constructor sets context, instance, function table, register addresses, shifts, and masks. The DCN20 constructor reuses the same destroy behavior but installs the DCN20 function table.

## Dependencies
The file depends on `dm_services.h`, `dcn10_ipp.h`, and `reg_helper.h`; it also relies on kernel allocation semantics for `kfree()`.

## Integration Points
Resource construction creates IPP instances for DCN10 or DCN20-style register layouts, then higher layers interact through the generic `input_pixel_processor` base. Cursor and format register metadata lives in the header but is not manipulated here.

## Risks
The destroy callback assumes the object was dynamically allocated as `struct dcn10_ipp`. Stack/static instances or different wrappers would be invalid. Function tables currently expose no programming callbacks beyond destruction.

## Test/Build Signals
Build signals are successful compilation against the IPP base type and register metadata. Runtime signals include clean creation/destruction and no leaks or invalid frees under resource teardown.
