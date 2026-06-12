# Research: sources/linux/drivers/dma/dw-edma/dw-edma-v0-debugfs.h

## Purpose
- Declares the optional debugfs enable hook for the eDMA v0 backend and provides a no-op stub when `CONFIG_DEBUG_FS` is disabled.
- Keeps debugfs wiring out of the main backend logic when the feature is not built.

## Important APIs/Data Structures
- Exposes `dw_edma_v0_debugfs_on(struct dw_edma *dw)` under `CONFIG_DEBUG_FS`.
- Provides an inline empty stub with the same signature otherwise.

## Control Flow
- No standalone runtime behavior exists here.
- The header allows backend code to call `dw_edma_v0_debugfs_on()` unconditionally while build-time configuration selects the real implementation or the stub.

## Dependencies
- Depends on the public eDMA declaration path from `<linux/dma/edma.h>`.
- Couples to the implementation in `dw-edma-v0-debugfs.c` when debugfs is enabled.

## Integration Points
- Included by `dw-edma-v0-core.c` so backend registration can offer debugfs support without preprocessor clutter in the caller.
- Maintains a standard kernel pattern for feature-gated helper hooks.

## Risks
- Minimal file, but signature drift between the declaration and implementation would break debugfs-enabled builds.
- Stubbed behavior means missing debugfs output is expected when disabled, so observability regressions can hide behind configuration differences.

## Test/Build Signals
- The main signal is successful compilation with and without `CONFIG_DEBUG_FS`.
- Runtime signal is whether the backend produces debugfs content only in the enabled configuration.
