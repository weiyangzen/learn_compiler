# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/mem_input.h

## Purpose
Defines the memory input/HUBP-facing interface for surface addressing, DCC, viewport programming, watermarks, VM aperture/context setup, tiling, flips, blanking, and cursor programming.

## Important APIs/Data Structures
`cstate_pstate_watermarks_st`, `dcn_watermarks`, `union dcn_watermark_set`, and `dce_watermarks` carry latency and watermark data. `stutter_modes` records power-saving modes. `mem_input` stores request/current plane addresses and instance state. `vm_system_aperture_param` and `vm_context0_param` carry GPU VM aperture and page-table parameters. `mem_input_funcs` is the main API for DLG/TTU/RQ setup, DCC, viewport, marks, allocation/free, flip/address programming, PTE/VM, surface config, pending flip query, DCHUB update, blanking, cursor, and tiling clear.

## Control Flow
Plane enablement programs surface config and VM state, sets watermarks and viewport, then submits flip/address changes. Cursor updates and blanking are independent callbacks during scanout changes.

## Dependencies
Includes `dc.h`, graphics object IDs, DML display mode structs, and DML2 DCHUB register definitions.

## Integration Points
Resource and plane programming code use this as the frontend memory-fetch contract feeding DPP/transform and MPC.

## Risks
Watermark, DCC, tiling, and VM fields are tightly coupled to mode validation; stale values can cause memory faults, underflow, or bad flips.

## Test/Build Signals
Build validates DML/DML2 type availability. Runtime signals include flip-pending behavior, cursor correctness, underflow-free scanout, DCC surfaces, and VM fault absence.
