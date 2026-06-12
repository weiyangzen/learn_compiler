# Research: sources/linux/drivers/scsi/arm/eesox.c

## Purpose
Implements the EESOX "Fast" SCSI expansion-card driver around the generic FAS216 core, supporting real DMA when available, pseudo-DMA/PIO buffer movement, interrupt gating, and runtime bus termination control.

## Important APIs/Data Structures
`struct eesoxscsi_info` embeds `FAS216_Info`, expansion-card pointer, mapped base, control-port address, current control register value, and a 256-entry local SG array. IRQ callbacks `eesoxscsi_irqenable()`/`irqdisable()` update `EESOX_INTR_ENABLE`. `eesoxscsi_terminator_ctl()` updates `EESOX_TERM_ENABLE` under the host lock. DMA callbacks are `eesoxscsi_dma_setup()`, `eesoxscsi_dma_pseudo()`, and `eesoxscsi_dma_stop()`. Sysfs attribute `bus_term` exposes termination state.

## Control Flow
Probe maps the IOCFAST window, allocates a host, initializes control bits from the `term` module parameter, configures FAS216 I/O, timing, sync, disconnect, and DMA callback fields, sets expansion-card IRQ status/mask, creates `bus_term`, initializes FAS216, requests IRQ, optionally requests and configures DMA, and then adds/scans the host via `fas216_add()`. IRQs call `fas216_intr()`. Real DMA setup maps the current SCSI pointer into the local SG array and programs the DMA channel when available and large enough; otherwise `fasdma_pseudo` is selected. Pseudo-DMA reads/writes poll FAS216 interrupt state and board DMA status, then move data in aligned 16-bit/32-bit chunks via `EESOX_DMADATA`.

## Dependencies
Depends on expansion-card APIs, memory-mapped I/O, ARM DMA APIs, DMA mapping, SCSI host/EH APIs, `scsicam`, local `fas216.h`, and `arm_scsi.h`.

## Integration Points
Registers an `ecard_driver` for `MANU_EESOX/PROD_EESOX_SCSI2`. Integrates with FAS216 queueing and EH through `eesox_template`. Provides both legacy proc write control (`EESOXSCSIterm=0/1`) and a device attribute `bus_term`. Uses `fas216_print_host()`, `fas216_print_stats()`, and `fas216_print_devices()` for reporting.

## Risks
Pseudo-DMA uses tight polling loops and manual alignment logic; incorrect FIFO status interpretation can lose or duplicate bytes. `dma_map_sg()` return value is not checked. Sysfs/proc termination writes parse only the first byte and treat any nonzero character as enable. Error cleanup in probe calls `fas216_remove()` before a successful `fas216_add()` path in one branch, so changes around resource ordering require care. Fixed `NR_SG` capacity is enforced indirectly by `copy_SCp_to_sg()`.

## Test/Build Signals
Build requires FAS216, ARM DMA, expansion-card, and sysfs device attribute support. Runtime tests should cover IRQ enable/disable, termination module parameter and sysfs writes, DMA and pseudo-DMA transfers with aligned and halfword-aligned buffers, FAS216 scan/reporting, and clean remove after failed resource acquisition.
