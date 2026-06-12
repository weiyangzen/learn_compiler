# Research: sources/linux/drivers/dma/dmatest.c

## Purpose
- Implements the generic DMA Engine self-test module used to validate memcpy, memset, XOR, and PQ operations on registered DMA channels.
- Provides a module-parameter-driven harness that can discover channels dynamically, spawn per-channel worker threads, and optionally block until finite test runs complete.

## Important APIs/Data Structures
- `struct dmatest_params` snapshots user-configurable knobs such as buffer size, channel/device filters, iteration count, alignment, timeout, and polling mode.
- `struct dmatest_info` is the global run state containing the active channel list, error status, parameter snapshot, and the mutex that serializes reconfiguration.
- `struct dmatest_thread`, `struct dmatest_chan`, `struct dmatest_data`, and `struct dmatest_done` model per-thread execution, per-channel thread groups, source/destination buffers, and completion signaling.
- Core helpers include `dmatest_func()` for the worker loop, `dmatest_verify()` for pattern checking, `request_channels()` for channel discovery, and `dmatest_run_set()` / `dmatest_chan_set()` for module-parameter control.

## Control Flow
- Initialization arrives through `dmatest_init()`, which optionally starts tests requested at boot and then marks the module as ready for runtime `run=` control.
- Channel discovery flows through `add_threaded_test()` and `request_channels()`, which request DMA channels by capability mask and create worker threads for the supported operations on each channel.
- Each worker thread runs `dmatest_func()`: allocate test buffers, map them for DMA, prepare the matching DMA transaction, submit it, wait for completion or poll, then verify memory contents unless `noverify` is set.
- Completion handling uses `dmatest_callback()` or `dma_sync_wait()` for polled mode; failures route through timeout, mapping, prep, submit, or verification error paths and are counted in the final summary.
- Stop and cleanup flow through `stop_threaded_test()` and `dmatest_cleanup_channel()`, which stop kthreads, terminate outstanding DMA work, and release channels.

## Dependencies
- Depends on the DMA Engine core APIs from `<linux/dmaengine.h>` and DMA mapping support from `<linux/dma-mapping.h>`.
- Uses kernel threading, wait queues, freezer integration, random number generation, module parameters, and ktime accounting.
- Relies on driver-provided `device_prep_*`, `dma_async_issue_pending()`, `dma_async_is_tx_complete()`, and `dmaengine_terminate_sync()` implementations.

## Integration Points
- Exercises any DMA Engine provider that advertises `DMA_MEMCPY`, `DMA_MEMSET`, `DMA_XOR`, or `DMA_PQ` capabilities.
- Uses channel names and device names as externally visible selectors, so provider naming affects how users target tests.
- Serves as a regression harness for DMA provider drivers, especially around completion ordering, timeout behavior, alignment, and DMA mapping correctness.

## Risks
- Timeout cleanup assumes drivers implement termination correctly; the callback warning explicitly notes possible late completions after thread teardown.
- Polling mode is incompatible with `DMA_COMPLETION_NO_ORDER`, so misreported capability flags can yield confusing behavior.
- Verification relies on exact pattern preservation outside copied regions; drivers with cache-coherency or boundary bugs will be exposed here, but false positives are possible if mappings are mishandled.
- Reconfiguration is serialized with a mutex, but thread lifecycle and module-parameter interactions are still subtle around `pending`, `done`, and boot-time start behavior.

## Test/Build Signals
- Build success confirms the DMA Engine test module still matches the kernel DMA API surface and module parameter interfaces.
- Runtime signals are the per-thread summary lines, verbose pass/fail logs, timeout messages, and `test_list` output.
- Good regression targets include finite runs with `wait=1`, polled versus interrupt completion, explicit alignment and transfer size constraints, and running against multiple channel/provider types.
