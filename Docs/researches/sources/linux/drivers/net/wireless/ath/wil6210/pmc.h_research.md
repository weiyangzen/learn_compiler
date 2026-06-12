# Research: sources/linux/drivers/net/wireless/ath/wil6210/pmc.h

## Purpose

`pmc.h` declares the packet memory capture interface shared between PMC implementation and debugfs. It is the small public contract for initializing, allocating, freeing, reading, seeking, and reporting PMC buffers.

## Important APIs and Data Structures

- `PCM_DATA_INVALID_DW_VAL` defines the sentinel dword used to initialize or identify invalid PMC data.
- `wil_pmc_init()`, `wil_pmc_alloc()`, `wil_pmc_free()`, and `wil_pmc_last_cmd_status()` manage capture lifecycle and firmware command status.
- `wil_pmc_read()` and `wil_pmc_llseek()` provide file operations for binary capture data.
- `wil_pmcring_read()` provides a seq_file report for PMC ring state.

## Control Flow

This header has no executable flow. It allows `debugfs.c` to call PMC functions implemented in `pmc.c` without depending on PMC internals.

## Dependencies

The declarations depend on Linux types and forward-declared kernel structures such as `struct file`, `struct seq_file`, and `struct wil6210_priv` from included driver headers at use sites.

## Integration Points

`debugfs.c` includes this header to expose `pmccfg`, `pmcdata`, and `pmcring`. `pmc.c` implements the declared APIs and owns the underlying DMA resources.

## Risks

The header intentionally exposes only coarse lifecycle functions; callers must preserve the expected ordering of init, alloc, read/seek, and free. Any signature change must be coordinated with debugfs file operations.

## Test and Build Signals

Build signals are successful compilation of both `pmc.c` and `debugfs.c` against these prototypes. Runtime signals are driven by the debugfs PMC files and should show correct command status and safe cleanup.
