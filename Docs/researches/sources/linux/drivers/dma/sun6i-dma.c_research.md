# Research: sources/linux/drivers/dma/sun6i-dma.c

## Purpose
This driver implements the Allwinner sun6i-family DMA engine for Linux DMAengine. Unlike the sun4i driver, this hardware supports linked-list items (LLIs), so the driver can build real hardware descriptor chains for memcpy, slave SG, and cyclic transfers. It also multiplexes many virtual channels onto a smaller set of physical channels with a pending list and a tasklet-based scheduler.

## Important APIs and Data Structures
`struct sun6i_dma_dev` is the controller root object. It holds the DMAengine device, MMIO base, clocks, reset control, IRQ, a controller-wide tasklet, a pending-vchan list, a DMA pool for LLIs, arrays of physical and virtual channels, and the matched `struct sun6i_dma_config`.

`struct sun6i_dma_config` captures SoC-specific differences: channel/request counts, DRQ and mode bit placement, supported burst lengths and address widths, whether upper address bits must be encoded in `para`, whether an MBUS clock is required, and whether clock autogating must be enabled.

`struct sun6i_dma_lli` is the hardware descriptor layout. It stores precomputed configuration, source/destination addresses, length, parameter bits, physical next-pointer, and a software-only `v_lli_next` pointer used for traversal and freeing.

`struct sun6i_desc` wraps a chain of LLIs in a `virt_dma_desc`. `p_lli` points to the first hardware descriptor and `v_lli` to the first software object.

`struct sun6i_pchan` represents a hardware channel, including current assigned virtual channel, active descriptor, and a `done` pointer used by the tasklet to detect post-interrupt cleanup.

`struct sun6i_vchan` is the client-visible channel. It embeds `virt_dma_chan`, stores the selected DRQ port and slave config, tracks the assigned pchan, and marks whether the current workload is cyclic.

Important entry points include `sun6i_dma_prep_dma_memcpy()`, `sun6i_dma_prep_slave_sg()`, `sun6i_dma_prep_dma_cyclic()`, `sun6i_dma_issue_pending()`, `sun6i_dma_pause()`, `sun6i_dma_resume()`, `sun6i_dma_terminate_all()`, `sun6i_dma_tx_status()`, and `sun6i_dma_probe()`.

## Control Flow
`sun6i_dma_probe()` selects matched SoC data, maps the register bank, obtains clocks and reset control, creates the DMA pool for LLIs, configures the DMAengine capability set, derives or reads physical-channel and request counts from device tree, allocates pchan/vchan arrays, initializes the scheduler tasklet, enables reset and clocks, requests the IRQ, registers the DMAengine device, and publishes the OF DMA controller.

Descriptor preparation constructs hardware LLI chains directly. `sun6i_dma_prep_dma_memcpy()` allocates a single LLI for SDRAM-to-SDRAM copy with fixed 4-byte width and burst settings. `sun6i_dma_prep_slave_sg()` validates the slave configuration through `set_config()`, then allocates one LLI per SG segment and fills addresses, DRQ IDs, IO-vs-linear addressing mode, and optional high-address encoding through `sun6i_dma_set_addr()`. `sun6i_dma_prep_dma_cyclic()` builds one LLI per period and makes the list circular by pointing the last node back to the first.

Work submission is decoupled from hardware allocation. `sun6i_dma_issue_pending()` adds a virtual channel to `sdev->pending` if it has issued descriptors and no assigned pchan, then schedules the controller tasklet. The tasklet first revisits active pchans whose previous descriptors have completed; if a vchan has more queued work, `sun6i_dma_start_desc()` dequeues and starts the next descriptor on the same hardware channel, otherwise the tasklet frees that pchan. In a second phase, it assigns idle physical channels to pending vchans and starts their first descriptor.

`sun6i_dma_start_desc()` is the point where virt-dma and hardware meet. It removes the next descriptor from the vchan queue, stores it in the pchan, programs the appropriate interrupt type (`DMA_IRQ_QUEUE` for normal descriptors, `DMA_IRQ_PKG` for cyclic), writes the first LLI pointer into `DMA_CHAN_LLI_ADDR`, and starts the channel.

Interrupt handling in `sun6i_dma_interrupt()` walks the per-group IRQ status registers, acknowledges bits, maps channels back to their current vchans, and either invokes cyclic callbacks immediately or marks a non-cyclic descriptor complete with `vchan_cookie_complete()` while saving it in `pchan->done`. The tasklet is then scheduled to continue queue progression and pchan reassignment outside hard IRQ context.

Pause, resume, and terminate paths treat queued and running work differently. If a vchan has no pchan yet, pause removes it from the pending list and resume re-adds it. If a pchan is active, pause/resume directly write the channel pause register. Termination stops the hardware, detaches the pchan, handles cyclic descriptors specially so virt-dma can free them, and drains outstanding descriptors.

## Dependencies
The driver depends on Linux DMAengine, `virt-dma.h`, DMA pools, tasklets, clocks, resets, OF DMA registration, and generic platform-driver infrastructure. It also uses SoC-dependent callback hooks embedded in `struct sun6i_dma_config` to encode register fields differently across A31, A23, H3, A64, A100, H6, and related variants.

Hardware descriptor allocation specifically depends on `GFP_DMA32` for LLIs because the comment notes that mangled LLI addresses are avoided by allocating from the DMA32 zone.

## Integration Points
Firmware integration happens through the compatible table plus properties such as `dma-channels` and `dma-requests`. `sun6i_dma_of_xlate()` uses a one-cell specifier containing the DRQ port number and stores it in `vchan->port`.

Peripheral drivers integrate through standard `dma_slave_config` fields, which are translated by `set_config()` into bus-width and burst settings and by the prep functions into DRQ routing and addressing mode.

The controller also integrates with clock and reset subsystems. Some SoCs need clock autogating enabled after registration, and newer variants optionally require an MBUS clock in addition to the main functional clock.

## Risks
Queue progression depends on the IRQ-plus-tasklet split. If the tasklet is blocked or killed unexpectedly, non-cyclic descriptors can complete in hardware but never trigger reassignment of the freed physical channel.

The code assumes valid descriptor lookup in some status paths. In `sun6i_dma_tx_status()`, `vd = vchan_find_desc()` is immediately converted with `to_sun6i_desc(&vd->tx)` before the `if (vd)` branch, which is safe only if `vchan_find_desc()` never returns `NULL` for that path. That is a maintenance hazard and worth scrutiny.

Configuration validation is strict but still best-effort. Unsupported burst lengths are rounded down to the nearest power-of-two supported value by `find_burst_size()`, which may hide suboptimal client configurations instead of rejecting them.

Cyclic teardown is subtle. `sun6i_dma_terminate_all()` has to manually move an active cyclic descriptor into `desc_completed` before freeing, which indicates that cyclic lifecycle handling is not entirely natural for the underlying virt-dma flow and could regress if surrounding logic changes.

## Test and Build Signals
Build success requires DMAengine, platform-driver, clock, reset, tasklet, and OF DMA support, plus whichever Allwinner SoC config enables the matched compatible. The module registers through `module_platform_driver(sun6i_dma_driver)`.

Runtime validation signals visible in the file include:
- successful LLI pool creation and clock/reset enable during probe
- `dma_async_device_register()` and `of_dma_controller_register()` succeeding
- correct interrupt mode selection: queue completion for normal descriptors, package interrupts for cyclic descriptors
- `sun6i_get_chan_size()` returning decreasing residue for active transfers
- clean tasklet shutdown through `sun6i_kill_tasklet()` on remove/error unwind

The file also includes rich debug dumps for common registers, channel registers, and LLIs, which are the primary internal diagnostics for bring-up and fault analysis.
