# Research: sources/linux/drivers/remoteproc/omap_remoteproc.c

## Purpose
This file implements TI OMAP/DRA7 DSP and IPU remoteproc support. It boots and stops remote processors through reset and optional boot-register programming, manages mailbox virtqueue signaling, maps internal RAMs, configures timers and watchdog timers, integrates reserved memory, and supports runtime/system suspend with remote-side ACK handshakes.

## Important APIs/data structures
`struct omap_rproc` stores mailbox state, boot register data, internal memory map, timer arrays, autosuspend state, rproc pointer, reset, completion, functional clock, and suspend ACK state. `struct omap_rproc_boot_data` describes syscon boot address fields. `struct omap_rproc_mem` maps internal memories. `struct omap_rproc_timer` wraps OMAP dmtimer ops and IRQ state. `omap_rproc_ops` implements start, stop, kick, and da_to_va.

## Control flow
Probe validates DT, gets reset controls and firmware name, sets a 32-bit DMA mask, allocates the rproc, marks it IOMMU-backed, maps internal memories, reads optional boot data and timer phandles, initializes PM completion/autosuspend delay, obtains the functional clock, initializes reserved memory, and registers the rproc. Start writes a DSP boot address when needed, requests a mailbox, sends an echo request, enables timers/watchdog IRQs, deasserts reset, and enables runtime PM autosuspend. Stop resumes the device if needed, asserts reset, releases timers and mailbox, and marks runtime PM suspended. The mailbox callback handles crash, echo, suspend ACK/cancel, and virtqueue index messages.

## Dependencies
The driver depends on remoteproc, OMAP mailbox, OMAP dmtimer platform data, reset, clk/ti standby state, PM runtime, reserved memory, DMA/IOMMU integration, syscon/regmap, and optional watchdog timer configuration.

## Integration points
Compatible match data covers OMAP4/OMAP5 DSP/IPU and DRA7 DSP/IPU variants. Device tree supplies firmware name, internal memory resources, optional `ti,bootreg`, `ti,timers`, `ti,watchdog-timers`, reserved memory, and autosuspend delay. Runtime PM calls `_omap_rproc_suspend()` and `_omap_rproc_resume()` to coordinate mailbox messages, reset, timers, and IOMMU domain activation.

## Risks
Suspend is fragile because the remote ACK is not enough; the driver must also observe module standby before asserting reset. Mailbox payloads mix control values and vring indices, so out-of-band ranges must remain distinct. Timer setup has complex cleanup paths and shared watchdog IRQ handling. Missing reserved memory only warns, but many deployments still require a CMA pool for correct firmware/rpmsg behavior.

## Test/build signals
Build with OMAP remoteproc, mailbox, timers, reset, PM, IOMMU, and optional watchdog support. Runtime signals include successful mailbox echo reply, boot address alignment and write success, timer start/stop behavior, watchdog crash reports, virtqueue mailbox handling, runtime autosuspend/resume without IOMMU errors, and clean stop cleanup.
