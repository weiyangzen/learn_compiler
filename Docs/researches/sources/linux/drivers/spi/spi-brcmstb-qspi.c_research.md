# Research: sources/linux/drivers/spi/spi-brcmstb-qspi.c

## Purpose
This file is a thin platform wrapper for Broadcom set-top-box QSPI/MSPI controllers. It provides BRCMSTB-specific compatible strings and delegates all controller implementation to the common Broadcom QSPI core.

## Important APIs/Data Structures
The main data structure is `struct platform_driver brcmstb_qspi_driver`. Its probe calls `bcm_qspi_probe(pdev, NULL)`, remove calls `bcm_qspi_remove(pdev)`, and PM operations point to `bcm_qspi_pm_ops`. The OF match table contains `brcm,spi-brcmstb-qspi` and `brcm,spi-brcmstb-mspi`.

## Control Flow
At module load, `module_platform_driver` registers the wrapper driver. On probe, no wrapper-private state is allocated; the platform device is passed directly to the shared QSPI probe with no SoC-specific interrupt controller. On remove, the shared QSPI remove routine unregisters and tears down the controller.

## Dependencies
The file depends on Linux device, module, platform, OF support, and `spi-bcm-qspi.h` for the common entry points and PM ops. All register handling, interrupts, transfer logic, and SPI memory support live in `spi-bcm-qspi.c`.

## Integration Points
Device tree nodes with the BRCMSTB compatible strings bind here, but resources and IRQs must satisfy the common QSPI core's expectations. PM integration is inherited from the common driver.

## Risks
Because this wrapper passes NULL for `soc_intc`, platforms using these compatibles must expose direct interrupt resources rather than requiring muxed SoC interrupt callbacks. Any mismatch between compatible string and resource naming is reported by the common probe, not this wrapper.

## Test/Build Signals
Build signals include successful linkage against exported `bcm_qspi_probe`, `bcm_qspi_remove`, and `bcm_qspi_pm_ops`. Runtime signals include device-tree match on either compatible string, common probe success, working suspend/resume via the shared PM ops, and no missing IRQ/resource errors from the delegated core.
