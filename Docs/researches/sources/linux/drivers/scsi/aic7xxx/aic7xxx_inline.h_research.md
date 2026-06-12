# Research: sources/linux/drivers/scsi/aic7xxx/aic7xxx_inline.h

## Purpose
Declares the small cross-platform inline/public helper surface for the AIC7xxx core driver. It exposes sequencer pause control, DMA scatter/gather synchronization, register-width access helpers, SCB allocation/lookup/queueing helpers, sense-buffer lookup, transfer-info lookup, and the top-level interrupt entry point to code that includes the OS mapping layer and core implementation.

## Important APIs/Data Structures
The header declares `ahc_is_paused`, `ahc_pause`, `ahc_unpause`, `ahc_sync_sglist`, `ahc_fetch_transinfo`, `ahc_inw`, `ahc_outw`, `ahc_inl`, `ahc_outl`, `ahc_inq`, `ahc_outq`, `ahc_get_scb`, `ahc_free_scb`, `ahc_lookup_scb`, `ahc_queue_scb`, `ahc_get_sense_buf`, and `ahc_intr`. Its only inline function is `ahc_name`, which returns `ahc->name`.

The declarations depend on driver data structures defined elsewhere: `struct ahc_softc` for controller state, `struct scb` for software command blocks, `struct scsi_sense_data` for autosense storage, and `struct ahc_tmode_tstate`/`struct ahc_initiator_tinfo` for negotiated transfer settings.

## Control Flow
The header itself has no runtime control flow beyond the `ahc_name` accessor. It establishes call boundaries into `aic7xxx_core.c`: users can pause or unpause the sequencer before touching unsafe hardware state, synchronize an SCB scatter/gather list around DMA, fetch target transfer state, perform multi-byte register access over byte I/O primitives, allocate and return SCBs, queue an SCB for sequencer execution, retrieve the SCB's sense buffer, and dispatch adapter interrupts through `ahc_intr`.

## Dependencies
This file assumes `aic7xxx_osm.h` or an equivalent including context has already defined core types, integer typedefs such as `u_int` and `uint32_t`, and the low-level register/DMA environment. The include guard `_AIC7XXX_INLINE_H_` prevents duplicate declarations. Function bodies for all non-inline declarations are supplied by `aic7xxx_core.c`.

## Integration Points
`aic7xxx_core.c` includes this header to keep prototypes aligned with definitions, and OS/platform-facing driver code can include it to call common core helpers without knowing their implementation. The declared APIs are narrow integration points between bus attach/interrupt glue and the portable core: platform code can enter through `ahc_intr`, hand commands to the core through SCB helpers, and use pause/register helpers when coordinating hardware access.

## Risks
Because the header exposes low-level operations, callers must obey the core driver's sequencing assumptions. `ahc_pause`/`ahc_unpause` affect sequencer execution and interrupt handling; SCB helpers require valid `ahc_softc` and initialized SCB data; register-width helpers assume byte-register ordering; and `ahc_sync_sglist` only makes sense for SCBs with valid scatter/gather mappings. The `ahc_name` inline has no null checks and assumes `ahc` and `ahc->name` are valid.

## Test/Build Signals
A successful build should show this header included with complete type definitions and exactly one implementation of each declared function from the core object. Useful compile signals are absence of prototype mismatches for register helper widths, SCB helper return types, and interrupt entry signature. Runtime coverage comes indirectly from controller init, command queueing, interrupt completion, autosense, and recovery paths that exercise these declarations.
