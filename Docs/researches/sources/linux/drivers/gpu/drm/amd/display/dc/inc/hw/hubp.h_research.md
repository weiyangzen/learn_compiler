# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/hubp.h

## Purpose
`hubp.h` defines the HUBP abstraction, the per-pipe hub component that fetches surface and cursor data from memory, applies tiling/DCC/VM configuration, programs viewport and surface addresses, and feeds pixel data into the display pipe.

## Important APIs/data structures
Enums define cursor pitch, cursor lines per chunk, independent block size for DCC, and 3D LUT fast-load mode/format/addressing/width/crossbar options. `struct hubp` stores the function table, context, requested surface address, instance, runtime OPP/MPCC IDs, cursor attributes/position, cursor offload state, power-gated state, HUBP cursor caches, cursor rectangle, and MALL cursor flag.

`struct surface_flip_registers` captures surface control, primary/secondary surface and metadata addresses for luma/chroma, TMZ, immediate flip, VMID, and stereo state.

`struct hubp_funcs` exposes setup from DML/DML2 register data, interdependent setup, DCC control, reset, viewport programming, surface flip/address programming, PTE/VM programming, aperture and VM context programming, surface config, flip-pending query, blank controls, phantom post-enable, cursor attributes/position, disconnect, clock control, VTG select, state/reg reads, underflow clear/status, init, metadata load/status, triple-buffer control, GSL flip control, DML output validation, unbounded requesting, blank query, soft reset, flip interrupt, pstate/MALL/SubVP controls, update locks, extended blank, pipe read-start wait, MCACHE ID programming, 3D LUT fast-load address/config/DLG/crossbar/done, tiling clear, current read line, and DET config error query.

## Control flow
Plane programming configures VM/PTE, tiling/DCC, surface format/size, viewport, DML timing registers, and cursor state. Flip paths program addresses and poll pending state. Power and SubVP/MALL paths adjust HUBP clock, blanking, buffering, and cache selection.

## Dependencies
The header includes `mem_input.h`, cursor register caches, and DML2 DCHUB register/type headers.

## Integration points
`resource_pool`, `plane_resource`, and `pipe_ctx` all reference HUBP. HUBBUB supplies shared buffer/watermark context; DPP consumes the fetched stream; HWSS sequences HUBP setup, flip, blank, MALL, and cursor operations.

## Risks
VM, tiling, DCC, and surface address programming are high risk for memory faults or corruption. The function table contains a duplicated `hubp_soft_reset` declaration, so compilation is important. Immediate flips, triple buffering, and GSL require careful timing coordination.

## Test/build signals
Build signals include HUBP implementation vtables for each ASIC. Runtime signals include correct plane scanout, flips, cursor updates, DCC/tiling behavior, VM fault absence, MALL/SubVP operation, underflow-free updates, and correct 3D LUT fast-load behavior.
