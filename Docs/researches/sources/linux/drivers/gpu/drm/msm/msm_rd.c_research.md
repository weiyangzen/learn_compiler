# Research: sources/linux/drivers/gpu/drm/msm/msm_rd.c

## Purpose
This debugfs file captures MSM GPU command streams and buffer snapshots in freedreno RD format for crash and hang debugging.

## Important APIs/Data Structures
The main state is `struct msm_rd_state`, which holds the DRM device, open flag, read/write locks, waitqueue, circular FIFO, and backing buffer. The RD section enum defines record types such as GPU ID, chip ID, command strings, GPU address ranges, buffer contents, and command-stream addresses. Public functions are `msm_rd_debugfs_init()`, `msm_rd_debugfs_cleanup()`, and `msm_rd_dump_submit()`. The `rd_full` module parameter controls full buffer dumps.

## Control Flow
Initialization creates `rd` and `hangrd` debugfs files when GPU support exists. Opening a file enforces single-reader semantics, resets the FIFO, writes GPU/chip identifiers, and leaves the FIFO ready for producer writes. `msm_rd_dump_submit()` writes optional messages, task/fence metadata, buffer GPU addresses and contents, and command stream addresses. Reads drain the circular FIFO and wake writers.

## Dependencies
It depends on `CONFIG_DEBUG_FS`, debugfs, circular buffer macros, waitqueues, DRM file state, MSM GEM vaddr helpers, DRM GPUVM iteration, and MSM submit structures.

## Integration Points
Normal submit paths call `msm_rd_dump_submit(priv->rd, ...)`, while hang recovery uses `priv->hangrd`. VM_BIND submits dump VMAs, and legacy submits dump BO arrays plus command buffers.

## Risks
The FIFO is intentionally small and producers block while the debugfs file is open and full. `msm_rd_dump_submit()` assumes it is called under `gpu->lock`. Full dumps can be large and require successful CPU mappings of GEM objects. The local code dereferences `rd->open`, so callers should pass a valid RD state when debugfs is enabled.

## Test/Build Signals
Signals include `rd` and `hangrd` files appearing, GPU/chip headers on open, cffdump-compatible output, hang recovery writing the offending submit, and proper wakeup of blocked writers on file release.
