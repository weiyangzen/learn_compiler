# Research: sources/linux/sound/soc/fsl/fsl_ssi_dbg.c

## Purpose

This file implements debugfs support for the Freescale SSI driver. It records SSI interrupt/status events and exposes per-device counters through a `stats` debugfs file.

## Important APIs/Data Structures

- `fsl_ssi_dbg_isr(struct fsl_ssi_dbg *dbg, u32 sisr)` increments counters based on the SISR bits passed by the main SSI interrupt handler.
- `SIER_SHOW(flag, name)` emits a counter only when the corresponding compile-time SIER enable mask is nonzero.
- `fsl_ssi_stats_show` prints the collected counters to a seq_file.
- `DEFINE_SHOW_ATTRIBUTE(fsl_ssi_stats)` creates file operations for the read-only stats file.
- `fsl_ssi_debugfs_create` creates a directory named after the device and a `stats` file.
- `fsl_ssi_debugfs_remove` removes the debugfs subtree.

## Control Flow

The main driver's IRQ handler reads SISR and calls `fsl_ssi_dbg_isr`, which checks each status bit and increments matching counters in `struct fsl_ssi_dbg`. During probe, `fsl_ssi_debugfs_create` creates the debugfs directory/file. When userspace reads `stats`, `fsl_ssi_stats_show` prints one `name=value` line per known counter. Remove/error cleanup calls `fsl_ssi_debugfs_remove`.

## Dependencies

This file depends on Linux debugfs, seq_file helper infrastructure through `DEFINE_SHOW_ATTRIBUTE`, device naming, kernel integer types, and SSI bit definitions plus `struct fsl_ssi_dbg` from `fsl_ssi.h`. It is only built when the surrounding kernel configuration enables the matching object; the header supplies no-op stubs for non-debugfs builds.

## Integration Points

The only runtime integration point is `fsl_ssi_isr` in `fsl_ssi.c`, which feeds raw SISR values into the debug counter. The debugfs directory is named with `dev_name(dev)`, so it aligns with the platform device instance. The visible file is read-only and has no effect on audio behavior.

## Risks

Counters are plain unsigned integers updated from interrupt context and read without locking, so values are diagnostic and may be slightly inconsistent during concurrent reads. The `SIER_SHOW` macro tests constant SIER masks, not the runtime enabled interrupt mask, so the comment about enabled interrupts is compile-time oriented. Counter overflow is possible on long-running systems. Missing debugfs cleanup would leak entries, but remove/error paths call the cleanup helper.

## Test/Build Signals

Build should be checked with debugfs enabled and disabled; disabled builds rely on the stubs in `fsl_ssi.h`. Runtime validation can trigger SSI RX/TX interrupts and read the `stats` file under debugfs to confirm counters increase. The absence of a debugfs directory is expected when debugfs is not enabled or mounted.
