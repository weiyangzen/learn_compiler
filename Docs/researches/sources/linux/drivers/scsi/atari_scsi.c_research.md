# Research: sources/linux/drivers/scsi/atari_scsi.c

## Purpose

`atari_scsi.c` is the Atari TT/Falcon platform-specific wrapper around the generic NCR5380 SCSI core. It supplies register accessors, DMA setup/residual handling, interrupt handlers, host reset behavior, module parameters, and platform-driver probe/remove glue for Atari native SCSI hardware.

## Important APIs/Data Structures

- The file maps NCR5380 core hooks through macros such as `NCR5380_read`, `NCR5380_write`, `NCR5380_dma_xfer_len`, and `NCR5380_acquire_dma_irq`.
- `atari_scsi_reg_read` and `atari_scsi_reg_write` are runtime-selected function pointers for TT versus Falcon register access.
- Global DMA state includes `atari_dma_residual`, `atari_dma_startaddr`, `atari_dma_active`, `atari_dma_buffer`, `atari_dma_phys_buffer`, `atari_dma_orig_addr`, and `atari_dma_stram_mask`.
- `atari_scsi_template` is the SCSI host template for queueing, abort, reset, geometry, and NCR5380 command-private size.
- `atari_scsi_probe()` and `atari_scsi_remove()` are the platform lifecycle entry points.

## Control Flow

At probe time the driver obtains the IRQ resource, selects TT or Falcon register access, configures `can_queue` and scatter-gather limits, optionally reads host ID from setup or NVRAM, allocates a Falcon ST-RAM bounce buffer when required, allocates a `Scsi_Host`, initializes the NCR5380 core, installs the TT IRQ handler if applicable, resets/scans the bus, and registers the host with the SCSI mid-layer.

During I/O, the NCR5380 core calls the Atari DMA hooks. `atari_scsi_dma_xfer_len()` decides whether DMA is allowed based on transfer length, platform, command class, direction, and ST-DMA constraints. `atari_scsi_dma_setup()` programs TT SCSI DMA directly or Falcon ST-DMA with 512-byte sector limitations and optional bounce buffering. Interrupt handling then computes residuals, fetches TT rest bytes when needed, copies Falcon bounce-buffer reads back to the original address, and finally calls `NCR5380_intr()`.

Reset handling disables active DMA state under local IRQ exclusion, delegates to `NCR5380_host_reset()`, then restores interrupts.

## Dependencies

This file depends heavily on Atari m68k platform headers: `asm/atarihw.h`, `asm/atariints.h`, `asm/atari_stdma.h`, `asm/atari_stram.h`, and hardware globals such as `tt_scsi_dma`, `st_dma`, `dma_wd`, and `tt_scsi_regp`. It also directly includes the local generic NCR5380 implementation through `NCR5380.h` and `NCR5380.c`.

## Integration Points

The main integration is with the SCSI mid-layer through `scsi_host_alloc()`, `scsi_add_host()`, `scsi_scan_host()`, and the `scsi_host_template`. It integrates with Atari shared DMA arbitration through `stdma_try_lock()`, `stdma_is_locked_by()`, and `stdma_release()`. NVRAM integration can provide the host ID. Platform-driver registration uses `module_platform_driver_probe()`, so runtime unbind is intentionally constrained.

## Risks

- The code contains duplicated assignments/conditions in the visible source, including a duplicated `atari_dma_residual = 0;` path and a duplicated tape condition in `falcon_classify_cmd()`. These are likely harmless but reduce audit confidence.
- Falcon ST-DMA can only handle 512-byte-aligned block transfers and has FIFO loss hazards on short reads; the command classifier is heuristic for unknown commands.
- Bounce-buffering is global, so concurrency expectations depend on the Falcon queue/DMA lock policy.
- TT DMA residual handling works around hardware prefetch quirks and Medusa-specific overrun behavior; regressions may only show on rare hardware.

## Test/Build Signals

Build signals include successful m68k/Atari configuration compilation with NCR5380 symbols and no section mismatch beyond the documented `__refdata` platform-driver case. Runtime signals are probe success on TT and Falcon variants, correct IRQ delivery, clean SCSI scan, DMA read/write validation across ST-RAM and non-ST-RAM buffers, and reset/abort behavior without stale DMA state.
