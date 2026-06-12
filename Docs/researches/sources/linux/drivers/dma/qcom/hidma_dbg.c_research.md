# Research: sources/linux/drivers/dma/qcom/hidma_dbg.c

## Purpose
This file provides debugfs observability for the HIDMA driver. It renders per-channel descriptor/TRE state and per-device ring/resource state so developers can inspect queued, active, and completed work plus low-level ring bookkeeping.

## Important APIs/Data Structures
- `hidma_ll_chstats()` prints the contents of one low-level TRE slot, including allocation, queueing, source/destination addresses, length, and error information.
- `hidma_ll_devstats()` prints low-level device state such as ring addresses, sizes, processed offsets, and pending count.
- `hidma_chan_show()` reports a virtual channel's software queues (`prepared`, `active`, `completed`) and then appends low-level device stats.
- `hidma_dma_show()` reports top-level mapped resource information and descriptor count.
- `hidma_debug_init()` and `hidma_debug_uninit()` create and remove the debugfs tree rooted at the HIDMA device name.

## Control Flow
- Probe in `hidma.c` calls `hidma_debug_init()` after DMAengine registration.
- `hidma_debug_init()` walks `dmadev->ddev.channels`, creates one `chanN` directory per DMAengine channel, and attaches a `stats` file using `DEFINE_SHOW_ATTRIBUTE(hidma_chan)`.
- A top-level device `stats` file exposes `hidma_dma_show()`.
- Reads of per-channel stats temporarily raise runtime PM usage, inspect software queue lists and low-level TRE state, then drop autosuspend usage again.
- Remove in `hidma.c` calls `hidma_debug_uninit()` to delete the tree recursively.

## Dependencies
- Depends on `hidma.h` internals, especially `struct hidma_lldev`, `struct hidma_tre`, `struct hidma_chan`, and `struct hidma_dev`.
- Uses debugfs, seq_file helpers, runtime PM APIs, and linked-list traversal over DMAengine channel/descriptor lists.
- Relies on the low-level layout and register bookkeeping maintained by `hidma_ll.c`.

## Integration Points
- Integrates with the HIDMA probe/remove lifecycle but does not participate in data movement.
- Gives kernel developers a supported inspection path for diagnosing queue stalls, ring offsets, callback metadata, and mapping resource issues.
- Per-channel debug directory naming uses the order of channels in `ddev.channels`, so it reflects how the front-end instantiates channels.

## Risks
- Debugfs reads inspect live state with only the locks already used by the underlying lists and runtime PM; output can be transient during active transfers.
- The file prints internal pointers and physical addresses, which is useful for diagnosis but increases exposure of implementation details.
- Because it depends on structure internals rather than wrappers, refactors in `hidma.h` or `hidma_ll.c` can silently stale the debug view.

## Test/Build Signals
- Build signal: requires debugfs and seq_file support; otherwise this file still compiles but is mainly valuable in debug-enabled kernels.
- Runtime signal: successful probe should create a debugfs directory named after the HIDMA device, with top-level `stats` and per-channel `chanN/stats` files.

