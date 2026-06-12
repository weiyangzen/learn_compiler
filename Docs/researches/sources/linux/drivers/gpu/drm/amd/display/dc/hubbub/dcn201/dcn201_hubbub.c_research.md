# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn201/dcn201_hubbub.c

## Purpose
Implements the DCN2.01 hubbub variant. It reuses much of DCN2.0 but trims VM initialization and stutter watermark programming, while providing a DCN2.01-specific function table and constructor.

## Important APIs and Data Structures
- `hubbub201_program_watermarks()` programs urgent and pstate watermarks, arbitration thresholds, and self-refresh control.
- `hubbub201_funcs` reuses DCN2 update/DCC/readback helpers but leaves `init_dchub_sys_ctx` and `init_vm_ctx` null.
- `hubbub201_construct()` initializes the shared `struct dcn20_hubbub` layout.

## Control Flow
Watermark programming accumulates pending state from urgent and pstate helpers, writes saturation level and minimum outstanding request threshold, and toggles self-refresh according to debug policy. Construction installs the DCN2.01 function table and default detile buffer size.

## Dependencies
The file depends on `dm_services.h`, DCN2 hubbub definitions, `dcn201_hubbub.h`, and register helpers. It reuses helper functions implemented in DCN1/DCN2 files.

## Integration Points
DCN2.01 resource construction calls `hubbub201_construct()`. The function table integrates with bandwidth and DCC code while deliberately not exposing VM context init callbacks.

## Risks
Null VM initialization callbacks require callers to guard feature use for this generation. Stutter watermark programming is skipped while self-refresh control is still toggled, so hardware expectations must match this variant.

## Test and Build Signals
Build signals include resolution of reused DCN2 helpers. Runtime signals include stable DCN2.01 watermark updates, DCC capability queries, and no calls through null VM init function pointers.
