# Research: sources/linux/include/sound/sdca_fdl.h

## Purpose
This header declares SDCA Function Download (FDL) state and APIs for interrupt-driven function data download, synchronization, and function reset.

## Important APIs/Data Structures
`struct fdl_state` stores begin/done completions, timeout delayed work, mutex, attached interrupt, active FDL set, and current file index. Macros define host/device FDL status combinations and masks for complete, more-files, file-available, transferred chunk/file, set-in-progress, reset, abort, acknowledge transfer, and needs-set states. APIs are `sdca_fdl_alloc_state`, `sdca_fdl_process`, `sdca_fdl_sync`, and `sdca_reset_function`.

## Control Flow
When FDL support is enabled, an interrupt gets FDL state allocation, interrupt processing advances transfers and completions, synchronization waits for the download lifecycle, and reset can be requested through the function's regmap. Timeout work protects against stalled UMP transactions. Disabled configs compile to zero-returning stubs.

## Dependencies
The header includes Linux completion and workqueue support and forward-declares device, regmap, SDCA FDL/function/interrupt types. Real implementations are gated by `CONFIG_SND_SOC_SDCA_FDL`.

## Integration Points
SDCA codec drivers use this with SDCA interrupt handling and regmap-backed function control. It complements `sdca.h` discovery and `sdca_asoc.h` component integration.

## Risks
FDL is asynchronous and interrupt-driven; completion, timeout, and IRQ paths must share `fdl_state` under the mutex correctly. Status masks must match SDCA control bit definitions supplied elsewhere. Disabled stubs can make downloads appear successful without doing work.

## Test/Build Signals
Build signals are SDCA FDL enabled and disabled configurations. Runtime signals include successful FDL state allocation, interrupt-driven transfer progress, timeout handling, sync completion, reset behavior, and clean teardown without pending work.
