# Research: sources/linux/drivers/dma/dw-edma/dw-hdma-v0-debugfs.h

## Purpose
- Declares the optional HDMA v0 debugfs enable hook and provides a no-op stub when debugfs is disabled.
- Keeps the HDMA backend code clean by hiding feature gating behind a common interface.

## Important APIs/Data Structures
- Exposes `dw_hdma_v0_debugfs_on(struct dw_edma *dw)` when `CONFIG_DEBUG_FS` is enabled.
- Provides an inline empty replacement otherwise.

## Control Flow
- No runtime behavior exists in the header itself.
- It supports unconditional calls from backend code while letting build configuration decide whether real debugfs setup occurs.

## Dependencies
- Depends on the eDMA public declaration path and the implementation in `dw-hdma-v0-debugfs.c`.

## Integration Points
- Included by `dw-hdma-v0-core.c` as the backend-facing debugfs hook contract.
- Follows the same pattern as the eDMA v0 debugfs header, keeping both backends consistent.

## Risks
- Signature drift would only surface in debugfs-enabled builds, so mismatches here can hide until less-common configurations are compiled.
- Feature stubbing means absence of runtime debugfs output is not itself proof of a bug.

## Test/Build Signals
- Successful compilation with and without `CONFIG_DEBUG_FS` is the primary signal.
- Runtime signal is whether HDMA debugfs content appears only in enabled builds.
