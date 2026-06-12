# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/ivsrcid_vislands30.h

## Purpose

This header documents Volcanic Islands interrupt-vector source IDs and extended IDs. It covers display, DMA, UVD/VCE, audio, ACP, SMU/thermal, VM, graphics, and SDMA interrupt sources for the VISLANDS30 generation.

## Important APIs/Data Structures

- Macros use `VISLANDS30_IV_SRCID_*` for source IDs and `VISLANDS30_IV_EXTID_*` for extended/context IDs.
- Display entries cover D1 through D6 vupdate, page flip, vertical interrupts, external timing sync/loss/signal, and related extended IDs.
- Media/system entries include UVD, VCE trap classes, ACP, audio, SMU display timer, and thermal events.
- Graphics/compute entries include VM protection/fault events, CP interrupt/error/fault sources, RLC performance monitor, GRBM timeout/idle, SQ interrupt, and SDMA events.
- Special non-hardware aggregate IDs include `VISLANDS30_IV_SRCID_VM_CONTEXT_ALL` and VM context extended IDs.

## Control Flow

The header contains no functions. Interrupt dispatch code matches a source ID and, for shared source IDs, the extended ID, then calls the relevant display, graphics, media, VM, thermal, or SDMA handler.

## Dependencies

The file has no includes. It depends on the Volcanic Islands hardware IV table and preserves names for compatibility with older AMDGPU/Radeon-era code.

## Integration Points

It integrates with display vblank/page-flip handling, VM fault handling, graphics command processor handling, SDMA fault/trap handling, UVD/VCE media interrupts, thermal/SMU interrupts, and ACP/audio interrupt paths.

## Risks

Several source IDs are reused with different extended IDs, especially display vertical/timing events. There is also a Carrizo-specific compute query constant in the same header. Consumers must not assume every macro is a real hardware source because the VM context aggregate IDs are driver conveniences.

## Test/Build Signals

Build signal: legacy Volcanic Islands interrupt code should resolve both source and extended ID macros. Runtime signal: D1-D6 display events, VM faults, CP interrupts, SDMA errors, and media traps should decode to the expected VISLANDS30 constants.
