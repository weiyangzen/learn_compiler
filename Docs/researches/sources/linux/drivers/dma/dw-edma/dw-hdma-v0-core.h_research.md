# Research: sources/linux/drivers/dma/dw-edma/dw-hdma-v0-core.h

## Purpose
- Declares the backend registration hook for native HDMA v0 support inside the shared eDMA framework.
- Provides the compile-time entry point the common core uses when the platform reports an HDMA-native map format.

## Important APIs/Data Structures
- Exposes `void dw_hdma_v0_core_register(struct dw_edma *dw);` as the sole public declaration in this header.
- Pulls in `<linux/dma/edma.h>` to ensure `struct dw_edma` is available to callers.

## Control Flow
- No direct runtime logic exists here.
- It participates in probe control flow by allowing `dw-edma-core.c` to select and install the HDMA backend ops table.

## Dependencies
- Depends on the implementation in `dw-hdma-v0-core.c` and the public eDMA declaration path.
- Requires that the caller has already allocated the top-level controller object.

## Integration Points
- Included by the common core source to bridge from generic probe logic into HDMA-specific hardware operations.
- The presence of this separate header preserves backend selection as an explicit build-time dependency.

## Risks
- Minimal surface area, but declaration/implementation mismatch would break backend registration at compile or link time.
- Any future backend initialization expansion would require synchronized updates here and in the common core.

## Test/Build Signals
- Successful compilation and linking with the common core is the main signal.
- Runtime verification is indirect through HDMA-native device probe success.
