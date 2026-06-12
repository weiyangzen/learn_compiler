# Research: sources/linux/drivers/scsi/arm/powertec.c

## Purpose
Implements the PowerTec SCSI expansion-card driver as a FAS216 client with optional real DMA, interrupt and terminator control registers, and proc/sysfs-style termination configuration.

## Important APIs/Data Structures
`struct powertec_info` embeds `FAS216_Info`, an expansion-card pointer, mapped base, current terminator control value, and a 256-entry local SG array. Expansion-card IRQ callbacks `powertecscsi_irqenable()`/`irqdisable()` write the board interrupt control register. `powertecscsi_terminator_ctl()` writes the termination control register. DMA callbacks are `powertecscsi_dma_setup()` and `powertecscsi_dma_stop()`. `bus_term` is exposed as a device attribute.

## Control Flow
Probe requests resources, maps IOCFAST, allocates a host, applies per-slot termination default, configures FAS216 register offset/shift/timing/sync/disconnect fields, installs DMA callbacks, sets expansion-card IRQ status/mask, creates `bus_term`, initializes FAS216, requests IRQ, optionally requests/configures DMA and enables `FASCAP_DMA`, then calls `fas216_add()`. IRQs are delegated to `fas216_intr()`. DMA setup only uses real DMA when `FASCAP_DMA` is set and FAS216 requires `fasdma_real_all`; it copies the active SCSI cursor to the local SG array, maps it, programs the DMA channel, and returns `fasdma_real_all`; otherwise it returns `fasdma_pio`.

## Dependencies
Depends on Acorn expansion-card APIs, ARM DMA APIs, DMA mapping, memory-mapped I/O, SCSI host/EH APIs, `scsicam`, local `fas216.h`, and `arm_scsi.h`.

## Integration Points
Registers an `ecard_driver` for `MANU_ALSYSTEMS/PROD_ALSYS_SCSIATAPI`. Uses FAS216 queueing/EH through `powertecscsi_template` and FAS216 diagnostic printers in `.show_info`. Termination can be controlled by the module `term` array, legacy proc write string `POWERTECSCSIterm=0/1`, and the `bus_term` device attribute.

## Risks
There is no pseudo-DMA callback, so non-real-DMA transfers rely on FAS216 PIO. Real DMA is selected only for transfer modes requiring all-request DMA, which may limit performance for asynchronous transfers. `dma_map_sg()` return value is ignored, and `copy_SCp_to_sg()` can BUG if the command has more segments than the fixed array. Termination writes are minimal parsing and any nonzero first byte enables termination.

## Test/Build Signals
Build requires FAS216, expansion-card support, ARM DMA, and sysfs attributes. Runtime tests should cover terminator default/control paths, IRQ delegation, DMA-channel acquisition/fallback to PIO, read/write data integrity, SCSI EH reset paths, and cleanup of IRQ/DMA/sysfs resources on remove.
