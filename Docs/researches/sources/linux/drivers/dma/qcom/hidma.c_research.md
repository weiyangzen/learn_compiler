# Research: sources/linux/drivers/dma/qcom/hidma.c

## Purpose
This file is the DMAengine-facing Qualcomm HIDMA channel driver. It turns the HIDMA low-level TRE ring engine into a DMAengine provider for memcpy and memset, manages descriptor pools, runtime PM, IRQ/MSI plumbing, sysfs/debugfs exposure, and platform registration.

## Important APIs/Data Structures
- `struct hidma_dev` is the controller object holding the DMAengine device, low-level HIDMA handle, mapped TRCA/EVCA resources, tasklet, IRQ state, sysfs attribute, and debugfs root.
- `struct hidma_chan` is the single exported DMA channel with `free`, `prepared`, `queued`, `active`, and `completed` descriptor lists plus `running`, `paused`, and `last_success` state.
- `struct hidma_desc` binds a DMAengine descriptor to one low-level TRE channel id (`tre_ch`).
- Key DMAengine entry points are `hidma_alloc_chan_resources()`, `hidma_free_chan_resources()`, `hidma_prep_dma_memcpy()`, `hidma_prep_dma_memset()`, `hidma_issue_pending()`, `hidma_tx_status()`, `hidma_pause()`, `hidma_resume()`, and `hidma_terminate_all()`.
- Hardware integration depends on the low-level API declared in `hidma.h`, especially `hidma_ll_request()`, `hidma_ll_set_transfer_params()`, `hidma_ll_queue_request()`, `hidma_ll_start()`, `hidma_ll_disable()`, and `hidma_ll_setup()`.

## Control Flow
- `hidma_probe()` enables runtime PM, maps TRCA/EVCA resources, discovers IRQ/MSI capability from ACPI match data, configures descriptor count, creates the low-level device with `hidma_ll_init()`, installs wired IRQs or MSI handlers, initializes one DMA channel, and registers the DMAengine device.
- `hidma_alloc_chan_resources()` preallocates a descriptor pool and reserves matching low-level TRE slots via `hidma_ll_request()`.
- `hidma_prep_dma_memcpy()` and `hidma_prep_dma_memset()` pull one free descriptor, program low-level transfer parameters, and move the descriptor onto the prepared list.
- `hidma_tx_submit()` (defined in this file) transitions prepared descriptors onto the queued list; `hidma_issue_pending()` moves queued descriptors to the active list, tells the low-level layer to queue each TRE, and starts the engine.
- Completion arrives through `hidma_callback()`, which moves the descriptor from active to completed, updates PM usage, and triggers `hidma_process_completed()` to finalize cookies, run dependencies, return descriptors to the free list, and invoke client callbacks with success or aborted status.
- Teardown flows through `hidma_terminate_channel()`, `hidma_terminate_all()`, `hidma_free_chan_resources()`, `hidma_shutdown()`, and `hidma_remove()`, all of which coordinate with runtime PM and low-level channel disable/reset.

## Dependencies
- Depends on `hidma_ll.c` for ring programming, interrupt decoding, and enable/disable/reset sequencing.
- Uses `hidma_dbg.c` and local sysfs helpers for observability.
- Tied to ACPI IDs rather than OF matching in this file; match data carries MSI and identity-register capability bits.
- Relies on DMAengine core, runtime PM, MSI APIs, generic IRQ handling, and `virt-dma`-style cookie/callback helpers.

## Integration Points
- Exposes `DMA_MEMCPY` and `DMA_MEMSET` capabilities to generic DMAengine clients.
- Binds to the companion management block indirectly: common IRQ and hardware policy belong to the separate HIDMA management driver, while this file handles per-channel data-path IRQs.
- Exports a `chid` sysfs attribute and a debugfs subtree for user-space inspection.
- Uses platform MSI allocation when supported, otherwise falls back to a wired interrupt path with the same low-level completion handling.

## Risks
- The driver creates only one DMAengine channel instance, so scaling assumptions must come from hardware TRE multiplexing rather than multiple exported channels.
- Descriptor/TRE accounting is split across free/prepared/queued/active/completed software lists and low-level pending rings; bugs in list transitions can strand resources.
- Error termination reports aborted completions after low-level disable; client code expecting silent drop-on-terminate may see callbacks.
- Runtime PM is on the hot path for issue and completion; PM failures can defer start through a tasklet and complicate debugging.
- Probe and remove order matters because the driver mixes devm-managed IRQs/resources with explicit low-level uninit and MSI free paths.

## Test/Build Signals
- Build signal: compiled as `module_platform_driver(hidma_driver)` and matched through `hidma_acpi_ids`.
- Runtime signal: successful probe needs two MMIO resources, one channel IRQ, a working DMA mask, and a functional low-level HIDMA setup.
- Operational signals include descriptor allocation success, low-level interrupt delivery, debugfs creation, `chid` sysfs creation, and PM autosuspend cycling after completions.

