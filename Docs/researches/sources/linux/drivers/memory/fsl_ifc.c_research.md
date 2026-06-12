# Research: sources/linux/drivers/memory/fsl_ifc.c

## Purpose
This driver initializes the Freescale Integrated Flash Controller, exposes global controller state to child flash/NAND drivers, routes controller and NAND interrupts, and populates child devices below the IFC bus node.

## Important APIs/Data Structures
The global `struct fsl_ifc_ctrl *fsl_ifc_ctrl_dev` is exported for users in other drivers. Exported helpers include `convert_ifc_address()` and `fsl_ifc_find()`, which map a physical bank base to an IFC bank by comparing CSPR base fields. The controller state, register layouts, endian-aware `ifc_in32()`/`ifc_out32()`, and event bits come from `<linux/fsl_ifc.h>`.

## Control Flow
Probe allocates the global controller, maps global registers with `of_iomap()`, records register endianness from `little-endian`, reads version and bank count, computes the runtime-register base offset, maps controller and optional NAND IRQs, initializes common event registers, initializes the NAND waitqueue, requests IRQs, and populates children. The controller IRQ reports chip-select mapping errors and also checks NAND status. The NAND IRQ only records NAND event status and wakes waiters.

## Dependencies
The driver depends on OF address/IRQ helpers, irqdomain mapping disposal, platform bus population, raw ioremap/iounmap, waitqueues, spinlocks, and Freescale IFC register definitions.

## Integration Points
It binds to `fsl,ifc` and runs at `subsys_initcall()` so child flash/NAND devices can probe later. Child devices are created with `of_platform_default_populate()`, including legacy `simple-bus` layouts. Other drivers use the exported global and helper functions to locate banks and wait for NAND events.

## Risks
The exported singleton means only one controller instance is represented. Probe failure paths manually free IRQ mappings and iounmap resources, so ordering matters. NAND operational and error events race through separate IRQ lines and are serialized with `nand_irq_lock`.

## Test/Build Signals
Build checks exported symbols and `<linux/fsl_ifc.h>` compatibility. Runtime signals include version/bank-count logs, successful child population, working `fsl_ifc_find()` for configured banks, NAND waitqueue wakeups, and transaction-error logs on invalid mappings.
