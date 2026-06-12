# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/optc.h

## Purpose
Declares the DCN Output Pipe Timing Combiner specialization, combining ODM and OTG state with `optc1_*` helper prototypes for timing, interrupts, reset, DRR, stereo, CRC, DSC, and VTG programming.

## Important APIs/Data Structures
`struct optc` embeds `struct timing_generator` and adds register/shift/mask tables, OPP count, timing limits, blanking/sync minima, vstartup/vupdate/vready/pstate offsets, patched timing, signal, and max frame count. Prototypes cover reading OTG state, timing validation/programming, vertical interrupts, global sync, CRTC disable, counters, blanking, reset triggers, locks, clock, DRR/vtotal, static screen, stereo, underflow, double buffers, active size, CRC, VTG params, and two-pixels-per-container checks.

## Control Flow
Constructed OPTC implementations install these functions into `timing_generator_funcs`; callers validate timing, program OTG/ODM timing and sync windows, then manage interrupts, blanking, DRR, CRC, and reset events around commits.

## Dependencies
Includes `timing_generator.h`, inheriting DC timing, CRC, DRR, and color/test-pattern definitions.

## Integration Points
OPTC consumes OPP outputs and drives stream/link encoders. IRQ services map vblank/vline sources to OPTC/OTG interrupt registers.

## Risks
Timing limits and vupdate/vready offsets are mode-critical; bad values can cause missed vblank, underflow, or unstable display timing.

## Test/Build Signals
Build checks prototype consistency with OPTC implementations. Runtime signals include mode-set success, vblank/vline IRQs, DRR behavior, CRC reads, and underflow status.
