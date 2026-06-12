# Research: sources/linux/drivers/scsi/aic7xxx/aic79xx_inline.h

## Purpose

This header provides small inline helpers and shared prototypes for the AIC79xx core driver. It is the fast-path bridge between the OS-neutral controller code and low-level operations such as mode tracking, scatter/gather sizing, sense-buffer access, and interrupt dispatch.

## Important APIs/Data Structures

- `ahd_name(struct ahd_softc *)` returns the controller instance name for diagnostics.
- `ahd_known_modes`, `ahd_build_mode_state`, and `ahd_extract_mode_state` maintain or encode the controller source/destination register modes stored in `struct ahd_softc`.
- `ahd_sg_size` selects `struct ahd_dma64_seg` versus `struct ahd_dma_seg` based on `AHD_64BIT_ADDRESSING`.
- `ahd_get_sense_buf` and `ahd_get_sense_bufaddr` expose per-SCB sense buffer storage.
- The header declares register accessors, SCB lookup/queue helpers, mode save/restore helpers, and `ahd_intr`.

## Control Flow

Most functions are direct accessors with no branching beyond `ahd_sg_size`. Mode helpers are used around register access paths that must preserve or force controller register windows. Sense helpers are used during completion and autosense processing to copy controller-owned sense data back to the Linux SCSI command.

## Dependencies

The header depends on prior definitions of `struct ahd_softc`, `struct scb`, `ahd_mode`, `ahd_mode_state`, scatter/gather segment structures, bus types, and register mode bit shifts. Those are supplied by `aic79xx_osm.h` including the core `aic79xx.h` definitions.

## Integration Points

The inline functions are consumed by Linux glue (`aic79xx_osm.c`), PCI setup (`aic79xx_pci.c`, `aic79xx_osm_pci.c`), and proc reporting (`aic79xx_proc.c`). They avoid duplicating core access patterns while letting Linux-specific code manipulate `ahd_softc` and `scb` internals.

## Risks

Mode helpers assume callers pass valid hardware mode values and restore saved state correctly. `ahd_sg_size` must match the DMA address mask selected during PCI probe; a mismatch would corrupt scatter/gather layout. Sense-buffer helpers return raw pointers and bus addresses, so lifetime and DMA synchronization are enforced outside this header.

## Test/Build Signals

Build coverage should catch missing type definitions and prototype mismatches. Runtime signals include successful command completion with autosense, no register-mode corruption during interrupts/recovery, and correct operation on both 32-bit and high-address DMA systems.
