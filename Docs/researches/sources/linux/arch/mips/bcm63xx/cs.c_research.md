# Research: sources/linux/arch/mips/bcm63xx/cs.c

## Purpose
Programs BCM63xx external chip-select windows, timing, and status registers for attached flash or peripheral devices.

## Important APIs/Data Structures
- Key functions: `is_valid_cs()`, `bcm63xx_set_cs_base()`, `bcm63xx_set_cs_param()`, `bcm63xx_set_cs_status()`
- Exported symbols: `bcm63xx_set_cs_base`, `bcm63xx_set_cs_timing`, `bcm63xx_set_cs_param`, `bcm63xx_set_cs_status`

## Control Flow
Validation starts with `is_valid_cs()`. The exported setters then compute encoded base/size or timing values, serialize access with a lock, and write the chip-select controller registers.

## Dependencies
- Headers: `<linux/kernel.h>`, `<linux/errno.h>`, `<linux/export.h>`, `<linux/spinlock.h>`, `<linux/log2.h>`, `<bcm63xx_cpu.h>`, `<bcm63xx_io.h>`, `<bcm63xx_regs.h>`, `<bcm63xx_cs.h>`
- Representative call dependencies: `bcm63xx_set_cs_base()` -> `is_valid_cs()`, `roundup_pow_of_two()`, `ilog2()`, `spin_lock_irqsave()`, `bcm_mpi_writel()`, `MPI_CSBASE_REG()`; `bcm63xx_set_cs_param()` -> `is_valid_cs()`, `spin_lock_irqsave()`, `bcm_mpi_readl()`, `MPI_CSCTL_REG()`, `bcm_mpi_writel()`, `spin_unlock_irqrestore()`; `bcm63xx_set_cs_status()` -> `is_valid_cs()`, `spin_lock_irqsave()`, `bcm_mpi_readl()`, `MPI_CSCTL_REG()`, `bcm_mpi_writel()`, `spin_unlock_irqrestore()`

## Integration Points
Used by flash and board-setup paths that need explicit chip-select memory windows.

## Risks
- The main risk is tight coupling to board or SoC-specific assumptions with limited self-validation in the file itself.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.
