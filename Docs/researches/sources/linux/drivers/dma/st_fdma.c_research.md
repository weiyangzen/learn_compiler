# Research: sources/linux/drivers/dma/st_fdma.c

## Purpose
This file implements the STMicroelectronics STi FDMA engine driver. It supports memcpy, slave SG, and cyclic DMA using `virt-dma`, allocates hardware node descriptors from a DMA pool, boots a companion slim remote processor for FDMA firmware, and exposes the controller as an OF DMA provider.

## Important APIs/Data Structures
- Private types come from `st_fdma.h`: `struct st_fdma_dev`, `struct st_fdma_chan`, `struct st_fdma_desc`, `struct st_fdma_hw_node`, and `struct st_fdma_cfg`.
- `st_fdma_desc` is a `virt_dma_desc` plus an array of software node wrappers pointing to DMA-pooled hardware nodes; `iscyclic` selects completion behavior.
- `st_fdma_chan` owns one `virt_dma_chan`, current descriptor pointer, request-line allocation state, cached `dma_slave_config`, and current FDMA request configuration.
- `st_fdma_dev` holds the DMAengine device, firmware/remoteproc handle, IRQ, request-line bitmap, and channel array.
- DMAengine callbacks are `st_fdma_alloc_chan_res`, `st_fdma_free_chan_res`, `st_fdma_prep_dma_cyclic`, `st_fdma_prep_slave_sg`, `st_fdma_prep_dma_memcpy`, `st_fdma_tx_status`, `st_fdma_issue_pending`, `st_fdma_terminate_all`, `st_fdma_slave_config`, `st_fdma_pause`, and `st_fdma_resume`.
- OF allocation goes through `st_fdma_of_xlate()`, which boots the FDMA remote processor, allocates a slave channel, decodes request-line arguments, and optionally reserves a paced DREQ line.

## Control Flow
- Probe reads SoC match data, parses `dma-channels` and derives a firmware filename, allocates channel state, requests the controller IRQ, allocates the slim remoteproc handle, initializes all `virt-dma` channels, reserves DREQ lines 0 and 31 for firmware use, sets DMAengine capabilities/callbacks, registers the DMAengine device, and registers as an OF DMA controller.
- `st_fdma_of_xlate()` validates the phandle, boots the remote processor, grabs any slave-capable DMA channel, records request-line/type/control fields, and for paced mode allocates a DREQ line from the shared bitmap.
- Channel resource allocation creates a DMA pool for `struct st_fdma_hw_node`; free releases any reserved DREQ line, clears `fdesc`, destroys the pool, resets the cached config, and shuts down the remote processor.
- Memcpy preparation allocates one descriptor/node, fills a free-running node with incrementing source/destination addresses and end-of-node interrupt, then returns `vchan_tx_prep()`.
- Slave and cyclic preparation share validation in `st_fdma_prep_common()`, configure request control with `config_reqctrl()`, allocate one node per SG/period, fill node chaining and direction-specific address semantics with `fill_hw_node()`, and mark only the last node (or every cyclic node) for interrupt-on-end.
- `st_fdma_issue_pending()` starts the next queued descriptor when the channel is idle. `st_fdma_xfer_desc()` grabs the next issued virtual descriptor, stores it as `fdesc`, writes the first node pointer and count into FDMA DMEM/peripheral registers, and issues a channel start command.
- The IRQ handler scans channel interrupt bits in pairs, updates channel status from channel command state, completes non-cyclic descriptors with `vchan_cookie_complete()`, emits cyclic callbacks for cyclic work, and starts the next queued descriptor when the active one finishes.
- Pause/resume and terminate are command-based: pause writes an FDMA pause command, resume rewrites the current command pointer, and terminate pauses the channel, clears `fdesc`, and frees all queued descriptors.

## Dependencies
- DMAengine and `virt-dma`.
- OF DMA provider support.
- ST slim remoteproc support from `linux/remoteproc.h` and `st_slim_rproc_*` helpers.
- DMA pool allocation for hardware nodes.
- IRQ core, scatterlist support, and standard kernel memory helpers.

## Integration Points
- OF clients provide a request line, optional request-control flags, and optional transfer type. Those settings directly shape DREQ reservation and how request control is written into FDMA DMEM.
- The driver is coupled to FDMA firmware management through `st_slim_rproc_alloc`, `rproc_boot`, and `rproc_shutdown`; DMA channel acquisition implicitly boots firmware.
- Channel/node register access goes through the memory regions exported by the slim remoteproc object, not only platform MMIO.
- DMAengine capabilities include `DMA_SLAVE`, `DMA_CYCLIC`, and `DMA_MEMCPY`, but `directions` only advertises device-to-memory and memory-to-device for slave operations.

## Risks
- `st_fdma_dreq_get()` effectively rejects retries after the first attempt because `try` is used as an error condition, so the comment about retrying on races does not match the implementation.
- `st_fdma_prep_slave_sg()` does not call `config_reqctrl()`, unlike cyclic preparation, so correctness depends on request control having already been configured through channel setup or prior operations.
- Probe registers the DMAengine device through `dmaenginem_async_device_register()`, which looks like a typo relative to the standard API name and is an obvious build-risk signal if not provided elsewhere.
- `st_fdma_desc_residue()` uses `fchan->fdesc` even when computing residue for a queued descriptor found by cookie, so queued-status residue may reflect the active descriptor’s node count/layout.
- Remote processor boot/shutdown is tied to channel allocation/free; repeated client churn can exercise firmware lifecycle paths heavily.

## Test/Build Signals
- Built as `module_platform_driver(st_fdma_platform_driver)`.
- OF matches cover three STiH407 FDMA instances with distinct firmware IDs.
- Probe validates DT channel count, IRQ availability, remoteproc allocation, DMAengine registration, and OF DMA provider registration.
- Runtime diagnostics include errors for invalid request lines, bad direction/width, non-multiple cyclic periods, DMA pool allocation failure, IRQ request failure, and remoteproc boot issues.
