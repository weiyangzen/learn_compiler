# Research: sources/linux/drivers/remoteproc/mtk_scp.c

## Purpose
This file implements MediaTek SCP remoteproc lifecycle support. It initializes single-core and dual-core SCP clusters, loads ELF firmware into SRAM/DRAM, initializes the shared IPI buffer, handles SCP interrupts and watchdog crashes, exposes helper APIs for client drivers, and attaches an rpmsg subdevice backed by MediaTek IPI transport.

## Important APIs/data structures
The core state is `struct mtk_scp` from `mtk_common.h`, with SoC-specific behavior supplied by `struct mtk_scp_of_data`. `scp_ops` implements prepare, unprepare, start, stop, load, da_to_va, parse_fw, and ELF sanity check. Exported helper APIs include `scp_get()`, `scp_put()`, `scp_get_device()`, `scp_get_rproc()`, codec capability accessors, and `scp_mapping_dm_addr()`.

## Control flow
Probe allocates a cluster, maps the `cfg` register block and optional `l1tcm`, populates child core platform devices, then initializes either one rproc or one rproc per child core. Per-core init resolves firmware name, allocates the rproc, maps `sram`, gets clocks, initializes optional reserved DMA memory, creates mutexes/waitqueues, registers the SCP init IPI, adds an rpmsg subdevice, and requests a threaded IRQ. Load enables the clock, asserts reset, runs SoC pre-load SRAM/cache setup, and copies ELF segments. Parse firmware locates the `.ipi_buffer` section or uses a default offset and clears shared send/receive buffers. Start deasserts reset and waits up to two seconds for `SCP_IPI_INIT`. Stop asserts reset and powers down watchdog/SRAM resources through SoC callbacks.

## Dependencies
The driver depends on remoteproc core, ELF parsing, DMA coherent memory, reserved memory, platform child population, clocks, IRQs, MediaTek public SCP headers, MediaTek rpmsg glue, and SoC register maps defined in `mtk_common.h`.

## Integration points
Device tree compatible data covers MT8183, MT8186, MT8188, MT8192, MT8195, and dual-core variants. The rpmsg integration uses `mtk_rpmsg_create_rproc_subdev()` with callbacks that bridge rpmsg namespace messages to `scp_ipi_send()` and handler registration. Client drivers find the SCP through a `mediatek,scp` phandle and use exported APIs from this file and `mtk_scp_ipi.c`.

## Risks
Clock handling assumes `clk_enable()` tolerates SoCs with `scp->clk = NULL` according to common clock API behavior. Firmware must provide or match the expected IPI buffer offset; otherwise shared buffers can overlap loaded code. Dual-core L2TCM power and offset programming must be serialized and balanced. Watchdog handling reports crashes for all cores in the cluster, which is correct for shared failures but broad for core-local interpretation.

## Test/build signals
Build with MediaTek SCP, rpmsg, remoteproc, DMA, reserved memory, and clock support. Runtime signals include successful child population, rproc registration for each core, firmware-ready IPI with version string, IPI send/ACK behavior, watchdog crash reporting, optional reserved-memory allocation, and clean reverse-order removal.
