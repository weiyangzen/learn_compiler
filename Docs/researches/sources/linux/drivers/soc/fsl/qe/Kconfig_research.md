# Research: sources/linux/drivers/soc/fsl/qe/Kconfig

## Purpose
This Kconfig file defines build-time options for the Freescale/NXP QUICC Engine and related CPM/QE communication blocks. It controls the core QE framework, UCC support tiers, TSA/QMC support, TDM enablement, and QE USB glue.

## Important APIs/Data Structures
The important symbols are `QUICC_ENGINE`, `UCC_SLOW`, `UCC_FAST`, `UCC`, `CPM_TSA`, `CPM_QMC`, `QE_TDM`, and `QE_USB`. The file does not define C APIs, but these symbols govern which source files and dependent subsystems are compiled.

## Control Flow
Configuration flow starts with `QUICC_ENGINE`, which is a boolean depending on device tree, MMIO, and architecture or compile-test support. `UCC_SLOW` and `UCC_FAST` default on based on consumers such as serial QE, CPM QMC, UCC Ethernet, and TDM. `UCC` defaults on when either UCC speed tier or CPM TSA with QUICC Engine is enabled. `QE_TDM` and `QE_USB` are hidden booleans selected by their consumers.

## Dependencies
The file depends on broader kernel symbols including `OF`, `HAS_IOMEM`, `PPC`, `ARM`, `ARM64`, `COMPILE_TEST`, `GENERIC_ALLOCATOR`, `CRC32`, `CPM1`, `FSL_SOC`, `FSL_UCC_HDLC`, and `USB_FSL_QE`.

## Integration Points
The Makefile in the same directory consumes these symbols to include `qe.o`, `qe_common.o`, `qe_ic.o`, `qe_io.o`, UCC files, TSA/QMC files, TDM, USB, GPIO, and port interrupt code. Driver source files use these symbols indirectly through compilation and sometimes direct `#ifdef` paths.

## Risks
Hidden default-y symbols can pull in support unexpectedly when consumers are enabled. `CPM_TSA` and `CPM_QMC` are tristate while much of QE is boolean, so link behavior must match consumer expectations. `QUICC_ENGINE` selects generic allocator and CRC32, which affects build dependencies outside this directory.

## Test/Build Signals
Build coverage should include native QE platforms and `COMPILE_TEST` for PPC/ARM/ARM64. Enabling `QUICC_ENGINE` should compile the core QE files; enabling UCC, TDM, USB, or GPIO consumers should pull the corresponding objects from the Makefile.
