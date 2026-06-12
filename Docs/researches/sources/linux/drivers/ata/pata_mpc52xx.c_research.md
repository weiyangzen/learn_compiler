# Research: sources/linux/drivers/ata/pata_mpc52xx.c

## Purpose
- Provides libata support for the Freescale MPC52xx on-chip IDE block, including custom PIO, MWDMA, and UDMA timing programming plus BestComm DMA offload.
- Uses device-tree-provided policy to decide which DMA modes are actually safe on a given board.

## Important APIs and Data Structures
- `struct mpc52xx_ata_priv` holds MMIO register bases, IRQ numbers, per-device timing caches, DMA-engine state, bus-period information, and BestComm task handles.
- `struct mpc52xx_ata_timings` stores the fully expanded register set for one attached device.
- Timing generation is split across `mpc52xx_ata_compute_pio_timings()`, `mpc52xx_ata_compute_mdma_timings()`, `mpc52xx_ata_compute_udma_timings()`, and `mpc52xx_ata_apply_timings()`.
- DMA helpers include `mpc52xx_ata_build_dmatable()`, `mpc52xx_bmdma_setup/start/stop/status()`, and the BestComm completion IRQ handler `mpc52xx_ata_task_irq()`.

## Control Flow
- Platform probe starts in `mpc52xx_ata_probe()`, which discovers bus frequency, maps the ATA register block, reads DT properties `mwdma-mode` and `udma-mode`, allocates private state, chooses the correct spec tables for 66 MHz vs. 132 MHz IPB, initializes BestComm DMA, and hardware-resets the ATA block.
- `mpc52xx_ata_init_one()` then allocates the libata host, populates nonstandard taskfile pointers into the SoC register block, and activates the port with `ata_bmdma_interrupt`.
- Mode setting callbacks recompute cached register sets per device and immediately apply them when that device becomes selected.
- DMA setup builds BestComm buffer descriptors from the SG list, configures FIFO and controller DMA mode bits differently for reads vs. writes, and marks the request as waiting for the BestComm task IRQ to set `ATA_DMA_INTR`.
- Resume reruns `mpc52xx_ata_hw_init()` and then calls `ata_host_resume()`.

## Dependencies
- Depends on OF/platform APIs, MPC52xx-specific register definitions, BestComm DMA libraries, and libata BMDMA/SFF infrastructure.
- Device tree policy is important because some boards or silicon revisions cannot safely support all DMA modes.

## Integration Points
- Integrates with libata through custom `ata_port_operations`, `ATA_PIO_SHT(DRV_NAME)`, and the normal host activation/suspend/resume entry points.
- Integrates with BestComm by using a separate DMA task IRQ and controller-specific buffer descriptor layout rather than PCI PRD tables.
- Integrates with the storage stack via dynamic DMA-mode masks derived from DT rather than hard-coding full controller capability.

## Risks
- The DMA path spans two interrupt domains: the ATA host interrupt and the BestComm task interrupt. Incorrect coordination would leave DMA status stuck or commands incomplete.
- Timing calculations depend on the measured IPB clock period and on selecting the matching spec table family; a mismatch changes every programmed register.
- The controller is board-sensitive enough that the source intentionally defaults DMA modes off unless the device tree opts in.

## Test/Build Signals
- Build coverage should include OF matching, BestComm APIs, and PM hooks.
- Runtime signals include probe-time rejection when bus frequency or IRQ mapping is missing, successful BestComm task allocation, and stable DMA completion with FIFO status checks.
- No in-file tests exist; the practical validation surface is DT-driven mode selection, DMA throughput, and suspend/resume on real MPC52xx boards.
