# Research: sources/linux/drivers/gpu/drm/i915/gvt/cmd_parser.h

## Purpose
`cmd_parser.h` exposes the GVT command parser interface to the rest of the virtualization subsystem.

## Important APIs and Data Structures
It defines `GVT_CMD_HASH_BITS` and forward-declares `struct intel_gvt`, `struct intel_shadow_wa_ctx`, `struct intel_vgpu`, and `struct intel_vgpu_workload`. Public functions are `intel_gvt_init_cmd_parser()`, `intel_gvt_clean_cmd_parser()`, `intel_gvt_scan_and_shadow_ringbuffer()`, `intel_gvt_scan_and_shadow_wa_ctx()`, `intel_gvt_update_reg_whitelist()`, and `intel_gvt_scan_engine_context()`.

## Control Flow
There is no local executable flow. Callers initialize the parser table at GVT setup, update register whitelist when needed, scan/shadow ring buffers and WA contexts per workload, optionally scan engine context state, and clean the parser at teardown.

## Dependencies
The header depends only on external struct declarations. The implementation depends heavily on GVT workload, GTT, MMIO, display, and scheduler internals.

## Integration Points
Scheduler and workload submission code include this header to invoke validation and shadowing before hardware submission. GVT initialization and teardown code use the init/clean functions.

## Risks
The hash-bit constant must match the hash table declaration in the owning GVT structure. The API names hide substantial side effects: scanning may allocate GEM objects, patch command memory, update pending events, and change virtual MMIO state.

## Test and Build Signals
Compile/link failures reveal signature drift between callers and `cmd_parser.c`. Runtime parser success is observed in workload submission paths rather than this header directly.
