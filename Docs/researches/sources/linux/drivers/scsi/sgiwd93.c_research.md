# Research: sources/linux/drivers/scsi/sgiwd93.c

## Purpose

`sgiwd93.c` is the SGI IP22 platform driver for WD33C93-based SCSI controllers attached through SGI HPC3 DMA hardware. It binds platform devices named `sgiwd93`, allocates a SCSI host using the shared WD33C93 core, translates WD33C93 DMA setup/stop callbacks into HPC descriptor-chain programming, registers interrupts, and scans the attached SCSI bus.

The file is hardware-specific glue: command selection and SCSI protocol handling are delegated to `wd33c93`, while this driver supplies register locations, host template details, interrupt wrapping, reset support, and DMA descriptor management for the SGI platform.

## Important APIs/data structures

- `struct ip22_hostdata` embeds `struct WD33C93_hostdata` as the first member and adds the DMA descriptor allocation (`cpu`/`dma`) plus the owning `struct device`.
- `struct hpc_chunk` wraps `struct hpc_dma_desc` with padding to keep descriptors quadword-aligned.
- `HPC_DMA_SIZE` reserves one page for HPC DMA descriptors; `DMA_DIR(d)` maps WD33C93 data-direction values to Linux DMA API directions.
- `sgiwd93_template` is the `scsi_host_template`. It uses `wd33c93_queuecommand`, `wd33c93_abort`, and `wd33c93_host_reset`, sets queueing limits, SCSI ID 7, `SG_ALL` scatter-gather support, and `cmd_size = sizeof(struct scsi_pointer)`.
- `sgiwd93_reset` is exported with `EXPORT_SYMBOL_GPL` and asserts `HPC3_SCTRL_CRESET` on the HPC SCSI control register.
- `sgiwd93_driver` is the platform driver with `probe` and `remove` callbacks and module alias `platform:sgiwd93`.

## Control flow

The module init path registers `sgiwd93_driver`. `sgiwd93_probe` reads platform data (`wdregs`, `hregs`, `unit`, `irq`), allocates a `Scsi_Host` with private `ip22_hostdata`, records the HPC register base and IRQ, allocates one page of noncoherent DMA memory for HPC descriptors, and initializes the circular descriptor chain with `init_hpc_chain`.

Probe then maps WD33C93 register access offsets into `wd33c93_regs`, configures WD33C93 host flags (`no_sync = 0`, `fast = 1`, `dma_mode = CTRL_BURST`), and calls `wd33c93_init` with `dma_setup`, `dma_stop`, and a 20 MHz clock. It requests the interrupt using `sgiwd93_intr`, stores the host in platform driver data, calls `scsi_add_host`, and starts device discovery with `scsi_scan_host`.

Interrupts call `sgiwd93_intr`, which takes `host->host_lock`, dispatches to `wd33c93_intr`, releases the lock, and reports `IRQ_HANDLED`.

When WD33C93 needs DMA, `dma_setup` records the direction, rejects empty/bogus transfers as already handled, calls `fill_hpc_entries` to map the active transfer buffer and build HPC descriptors in chunks of at most 8192 bytes, points `hregs->ndptr` at the descriptor chain, and starts HPC with `HPC3_SCTRL_ACTIVE`, adding `HPC3_SCTRL_DIR` for data-out. `dma_stop` stops/flushed HPC for data-in, clears control, and unmaps the single DMA mapping.

Removal calls `scsi_remove_host`, frees the IRQ, frees noncoherent descriptor memory, and drops the SCSI host reference. Probe error labels reverse partially completed setup in the same order.

## Dependencies

This file depends on SGI/MIPS platform headers for HPC3 and IP22 platform data (`asm/sgi/hpc3.h`, `asm/sgi/ip22.h`, `asm/sgi/wd.h`), the shared WD33C93 SCSI core (`wd33c93.h`), Linux platform-driver APIs, DMA mapping APIs including noncoherent allocations and `dma_sync_single_for_device`, interrupt APIs, and the SCSI host/midlayer APIs.

It assumes `struct sgiwd93_platform_data` supplies valid WD33C93 and HPC register pointers, unit number, and IRQ. It also assumes WD33C93 command state is carried through `struct scsi_pointer`, accessed with `WD33C93_scsi_pointer`.

## Integration points

The main integration point is the platform bus: a platform device named `sgiwd93` provides register/IRQ data and receives a `Scsi_Host` as driver data. The driver integrates with the SCSI core through `scsi_host_alloc`, `scsi_add_host`, `scsi_scan_host`, and `scsi_remove_host`. It integrates with WD33C93 through the host template callbacks and `wd33c93_init` DMA hooks. Hardware integration is via HPC3 SCSI registers (`ndptr`, `ctrl`) and HPC DMA descriptors.

`sgiwd93_reset` is exported for other SGI WD33C93 platform code that needs to reset the HPC SCSI engine by base address.

## Risks

DMA descriptor correctness is critical. `fill_hpc_entries` maps the WD33C93 buffer as a single DMA region, splits it into 8192-byte HPC descriptors, appends an EOX descriptor, and syncs the descriptor memory. Off-by-one descriptor sizing, missing EOX, or incorrect direction can corrupt transfers.

The code uses `dma_alloc_noncoherent` for descriptor memory and explicitly syncs descriptors before device use. Any changes must preserve noncoherent cache handling. The transfer buffer itself is mapped with `dma_map_single` and unconditionally unmapped in `dma_stop` when a real transfer exists.

The comment above the host template calls out an ABI/width hazard in SCSI abort/reset methods taking integer arguments rather than pointers, which can fail on 64-bit systems with addresses outside compat ranges. The driver is tightly coupled to legacy SGI IP22 hardware assumptions.

Probe error unwinding must remain balanced: IRQ allocation, descriptor allocation, and host references each have matching cleanup. `scsi_add_host` failure currently frees the IRQ and DMA memory.

## Test/build signals

Build signals are successful compilation for SGI/IP22-capable configurations with WD33C93 support and no missing platform-data types. Runtime signals are probe logs for each unit, successful IRQ request, `scsi_add_host` success, SCSI bus scan output, working command completion through `wd33c93_intr`, and clean remove/module-exit without leaked DMA mappings or IRQs. Hardware testing should include data-in and data-out transfers, zero-length commands, reset behavior through `sgiwd93_reset`, and module unload after active devices have been removed.

