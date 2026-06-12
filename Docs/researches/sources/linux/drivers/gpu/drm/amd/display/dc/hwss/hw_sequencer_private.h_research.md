# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/hw_sequencer_private.h

## Purpose
`hw_sequencer_private.h` defines the private implementation-side state and callback table for DCE/DCN hardware sequencers. It complements the public `hw_sequencer.h` interface with lower-level operations used by ASIC-specific sequencing code, especially pipe gating, plane disconnect/power-down, timing enable, workarounds, MALL/SubVP programming, and color-management programming.

## Important APIs/data structures
`enum pipe_gating_control` defines disable, enable, and init actions for pipe power gating. `struct dce_hwseq_wa` lists hardware workaround feature flags, including blend/CRTC trigger, DEGVIDCN workarounds, false OPTC underflow handling, self-refresh restrictions, HPO/OTG ordering, and hubp read-start waits. `struct hwseq_wa_state` tracks which workarounds have been applied and frame-specific state.

`struct hwseq_private_funcs` is the private vtable. It includes callbacks for stream gating, pipe initialization/reset, atomic plane disconnect/disable/power-down, MPCC updates, input/output transfer functions, power-down, display power/clock gating, blanking, stream timing enable, eDP backlight, vupdate interrupts, underflow checks, VGA/BIOS initialization, DPP/HUBP/DSC power gating, ODM programming, writeback-tree programming, MALL, pstate, pixel-rate divider calculation, controller application, link FIFO resync, MCM LUTs, wait-for-update handling, IP request control, and CM histogram programming.

`struct dce_hwseq` stores register tables, shift/mask tables, workaround flags/state, the private vtable, and framebuffer/UMA aperture addresses.

## Control flow
ASIC-specific code populates `dce_hwseq.funcs` and calls these helpers from public HWSS callbacks. The typical flow is to gate or ungate resources, update or disconnect plane/stream hardware, apply workarounds, program timing/color/power state, and sequence hardware block operations either directly or through `block_sequence_state` variants.

## Dependencies
The file includes `dc_types.h` and `hw_sequencer.h` and forward-declares DC state, pipe, timing generator, HUBP, DPP, OPP, MPCC blend config, and resource structures.

## Integration points
It is an internal bridge between public `hw_sequencer_funcs`, ASIC register programming files, and resource objects declared in `core_types.h` and `inc/hw/*`. Workaround flags here directly shape runtime paths in commit, power, and underflow handling.

## Risks
The private vtable is large and ASIC-sensitive; missing initializers can cause null callback crashes in paths that only exist on specific display generations. Workaround state can become stale across suspend/resume or pipe reallocation if not reset consistently.

## Test/build signals
Compilation of ASIC-specific HWSS initializers is the primary structural signal. Runtime signals include successful boot init, modeset, suspend/resume, plane disable/enable, MALL/SubVP transitions, color updates, and no unexpected underflows or power-gating hangs.
