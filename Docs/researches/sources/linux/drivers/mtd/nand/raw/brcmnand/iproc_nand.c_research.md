# Research: sources/linux/drivers/mtd/nand/raw/brcmnand/iproc_nand.c

## Purpose
This file adapts the shared Broadcom NAND core to iProc-based SoCs. It handles iProc-specific controller-ready interrupt registers and APB bus endian-mode switching around NAND data and parameter-page access.

## Important APIs and Data Structures
`struct iproc_nand_soc` embeds `struct brcmnand_soc` and stores IDM and external register bases plus a spinlock. Hook functions are `iproc_nand_intc_ack()`, `iproc_nand_intc_set()`, and `iproc_nand_apb_access()`. Register constants define controller-ready status in the external block and APB/int-control bits in the IDM block.

## Control Flow
Probe allocates private state, initializes the spinlock, maps named resources `iproc-idm` and `iproc-ext`, fills `ctlrdy_ack`, `ctlrdy_set_enabled`, and `prepare_data_bus`, then delegates to `brcmnand_probe()`.

The ack hook checks and clears `IPROC_NAND_CTLR_READY`. The enable hook toggles `IPROC_NAND_INT_CTRL_READ_ENABLE` under lock. The data-bus prepare hook toggles `IPROC_NAND_APB_LE_MODE` when needed: big-endian systems or NAND data access force little-endian APB mode during the access, while little-endian parameter-page access keeps APB in big-endian mode per the comment.

## Dependencies
The file depends on platform/OF/MMIO helpers, spinlocks, and `brcmnand.h`. It matches `brcm,nand-iproc` and requires both named resources.

## Integration Points
It registers platform driver `iproc_nand` and uses core remove/PM ops. The core calls the prepare/unprepare hook around flash-cache data access and uses the SoC interrupt hooks for controller-ready IRQ routing.

## Risks
APB endian mode is shared state protected by a spinlock; missing balanced prepare/unprepare calls could leave the bus in the wrong mode. The parameter-page exception is subtle and architecture-dependent. Missing named resources fail probe before core setup.

## Test and Build Signals
Build requires `CONFIG_MTD_NAND_BRCMNAND_IPROC`. Runtime signals include successful `iproc-idm` and `iproc-ext` mapping, controller-ready interrupts acknowledged through the external register, correct READID/parameter-page data under endian switching, and normal core scan/MTD registration.
