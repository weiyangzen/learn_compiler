# Research: sources/linux/drivers/media/platform/rockchip/rkisp1/rkisp1-debug.c

## Purpose
This file implements optional debugfs support for RKISP1. It exposes error/drop counters, sampled input signal status, and selected core/ISP/resizer/memory-interface register dumps.

## Important APIs/data structures
The main local type is `struct rkisp1_debug_register`, pairing live and shadow register offsets with display names. Exported APIs are `rkisp1_debug_init()` and `rkisp1_debug_cleanup()`. Debug counters are stored in `struct rkisp1_debug` inside `struct rkisp1_device`.

## Control flow
Register dump helpers first call `pm_runtime_get_if_in_use()` and return `-ENODATA` if hardware is powered down, then read each register and optional shadow register into a `seq_file`, and put runtime PM. Input status samples `RKISP1_CIF_ISP_FLAGS_SHD` 10,000 times with a 1 microsecond delay, counts hsync/vsync assertions and data bus bins, and prints a histogram. Init creates the device debugfs directory, counter files, an `input_status` file, and a `regs` subdirectory with dump files. Cleanup removes the directory tree recursively.

## Dependencies
It depends on `rkisp1-common.h` and `rkisp1-regs.h`, debugfs, seq_file, runtime PM, delay, and string helpers.

## Integration points
`rkisp1-dev.c` calls init after successful probe and cleanup during remove. ISR paths in capture, CSI, and ISP modules update counters that this file exposes.

## Risks
The local source includes duplicated `MI_MP_Y_SIZE_INIT` in the debug register list. Debug register access is intentionally conditional on runtime PM in-use state; users may see no data when the pipeline is stopped. The input sampler actively delays for about 10 ms and should remain debug-only.

## Test/build signals
Build is conditional through `CONFIG_DEBUG_FS`. Runtime validation should check debugfs file creation/removal, reads while streaming versus idle, counter increments from ISR error paths, and register dump formatting.
