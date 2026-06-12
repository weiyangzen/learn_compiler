# Research: sources/linux/drivers/spi/spi-iproc-qspi.c

## Purpose
Broadcom iProc QSPI SoC wrapper around the shared Broadcom QSPI core. It adapts iProc level-2 interrupt status, acknowledge, and enable registers to the generic `bcm_qspi` controller.

## Important APIs/Data Structures
- `struct bcm_iproc_intc` embeds `struct bcm_qspi_soc_intc`, stores the platform device, interrupt enable/status register mappings, spinlock, and endianness flag.
- `bcm_iproc_qspi_get_l2_int_status()` translates hardware interrupt bits into `MSPI_DONE`, `BSPI_DONE`, and `BSPI_ERR`.
- `bcm_iproc_qspi_int_ack()` writes per-interrupt status registers to acknowledge selected interrupt types.
- `bcm_iproc_qspi_int_set()` updates enable bits under a spinlock.

## Control Flow
- `bcm_iproc_probe()` allocates wrapper state, maps named resources `intr_regs` and `intr_status_reg`, detects big-endian MMIO from DT, clears/disables done interrupts, populates callback pointers in `soc_intc`, and calls `bcm_qspi_probe()`.
- The shared core calls the wrapper callbacks to read status, acknowledge, and enable/disable interrupts.
- `bcm_iproc_remove()` delegates teardown to `bcm_qspi_remove()`.

## Dependencies
- Depends on OF platform matching, named MMIO resources, shared local header `spi-bcm-qspi.h`, and Broadcom QSPI core APIs.
- Uses `bcm_qspi_readl()`/`bcm_qspi_writel()` so endian handling stays consistent with the shared core.

## Integration Points
- Registers platform driver `bcm_iproc` for `brcm,spi-nsp-qspi` and `brcm,spi-ns2-qspi`.
- Shares power-management ops from `bcm_qspi_pm_ops`.
- Provides SoC-specific interrupt-controller glue while all SPI/flash behavior lives in the common Broadcom QSPI core.

## Risks
- Named resource mismatches prevent probe before the shared core is reached.
- Interrupt bit translation depends on masks from the shared header; changes there must stay compatible with iProc register layout.
- Enable register updates are protected by a local spinlock, but status register ack loops are not locked.

## Test/Build Signals
- Build requires the shared Broadcom QSPI core and OF platform support.
- Probe tests should validate both compatible strings, big-endian and little-endian MMIO paths, and named resource availability.
- Runtime tests should cover MSPI done, BSPI done, BSPI error, interrupt enable/disable, acknowledge behavior, and suspend/resume through shared PM ops.
