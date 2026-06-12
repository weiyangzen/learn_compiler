# Research: sources/linux/drivers/dma/imx-sdma.c

## Purpose
This file implements the i.MX Smart DMA (SDMA) DMAengine driver. It manages SDMA scripts and firmware, channel contexts and buffer descriptors, event routing, slave and memcpy transfers, cyclic operation, and the platform-specific initialization needed to run the SDMA micro-engine.

## Important APIs/Data Structures
- `struct sdma_engine` is the controller object: MMIO base, clocks, script table, coherent channel-control/context memory, firmware state, channel 0 resources, IRQ, and `dma_device`.
- `struct sdma_channel` is the per-channel object with `virt_dma_chan`, active `sdma_desc`, transfer direction, peripheral type, event IDs, watermark/config registers, status, and async termination work.
- `struct sdma_desc` holds the `virt_dma_desc`, coherent buffer-descriptor array, residue bookkeeping, and period metadata.
- Hardware-facing layouts include `struct sdma_buffer_descriptor`, `struct sdma_channel_control`, and `struct sdma_context_data`.
- Key control entry points: `sdma_init()`, `sdma_load_firmware()`, `sdma_alloc_chan_resources()`, `sdma_config()`, `sdma_prep_slave_sg()`, `sdma_prep_dma_cyclic()`, `sdma_prep_memcpy()`, `sdma_issue_pending()`, `sdma_int_handler()`, and `sdma_terminate_all()`.
- Script-selection logic is centralized in `sdma_get_pc()` using SoC-provided `sdma_script_start_addrs`.

## Control Flow
- Probe allocates the engine, maps registers, prepares clocks, requests the single SDMA IRQ, allocates and seeds the script-address table, initializes all channels, optionally discovers IRAM, runs `sdma_init()`, applies event remapping, adds built-in script addresses, registers DMAengine and OF controller support, and asynchronously requests external firmware if named in device tree.
- `sdma_init()` enables clocks, allocates coherent channel-control/context memory, disables all events/channels, allocates channel 0’s descriptor, programs command-channel registers, sets priorities, and then disables the clocks again.
- Firmware loading validates the firmware header, downloads RAM code through channel 0 using `sdma_load_script()`, merges firmware script addresses with built-in defaults via `sdma_add_scripts()`, and marks `fw_loaded`.
- Channel allocation captures `struct imx_dma_data`, enables clocks, records event IDs and peripheral type, and sets channel priority.
- `sdma_config()` copies the slave config, extracts optional `sdma_peripheral_config`, enables event lines early, and delegates to `sdma_config_write()`/`sdma_config_channel()` for address, watermark, ownership, and script selection.
- `sdma_transfer_init()` allocates a descriptor plus coherent BD array, sets channel ownership for memcpy if needed, and loads the SDMA execution context for the channel through channel 0.
- Prep functions populate BDs for memcpy, SG, or cyclic use; cyclic mode sets `IMX_DMA_SG_LOOP` and uses wrapped/intr-enabled BDs.
- `sdma_issue_pending()` starts the next queued descriptor by programming the channel-control base/current BD pointers and setting the start bit.
- `sdma_int_handler()` acknowledges the global interrupt register, then per channel either advances cyclic buffers in place or marks a normal descriptor complete, completes the cookie, and starts the next queued descriptor.
- Termination disables the channel, moves active and queued descriptors to a terminated list, and frees them asynchronously after a delay to ensure the SDMA core has fully stopped.

## Dependencies
- Uses Linux DMAengine and `virt-dma`, firmware loading APIs, clocks, coherent DMA allocation, IRQs, genalloc for optional IRAM, OF DMA controller registration, syscon/regmap for event remap, and workqueues for deferred termination.
- Depends on `linux/dma/imx-dma.h` and SDMA-specific peripheral metadata from client drivers.
- Relies on SoC match data (`sdma_driver_data`) for event-space size, channel-enable register layout, built-in script addresses, clock-ratio quirks, and ECSPI script behavior.

## Integration Points
- Device-tree clients obtain channels through `sdma_xlate()` with three cells: DMA request, peripheral type, and priority.
- Client-provided `dma_slave_config` and optional `sdma_peripheral_config` shape watermark, FIFO topology, and software-done behavior.
- Channel 0 is reserved internally as the SDMA command channel and is never exposed through DMAengine enumeration.
- External firmware extends or replaces ROM script addresses, and some peripheral types explicitly require RAM scripts; those paths fail or warn if firmware has not yet loaded.

## Risks
- Script selection and context programming are central correctness points. A wrong script address or incorrect event-mask/watermark packing can break transfers while leaving the engine apparently alive.
- Firmware loading is asynchronous. Transfers requiring RAM scripts can race firmware availability; `sdma_transfer_init()` guards this with `fw_loaded` and emits a one-time warning.
- Cyclic residue and callback behavior depend on the BD ownership protocol (`BD_DONE`) and on promptly reassigning ownership; if callbacks or locking delay that too long, the engine can stop and need a restart.
- Termination relies on a post-stop delay documented by NXP; if hardware timing differs, descriptors could be freed while still observed by the core.

## Test/Build Signals
- Build signals include platform-driver registration, firmware declarations for supported SoCs, and the use of `dmaenginem_async_device_register()`.
- Runtime signals include probe warnings for missing firmware, logs for loaded firmware version, warnings when cyclic channels must be restarted, and errors on invalid peripheral sizes, event IDs, or BD sizing.
- Successful DMAengine registration plus OF controller registration are the main initialization milestones; correct slave/memcpy operation depends on later runtime configuration by clients.
