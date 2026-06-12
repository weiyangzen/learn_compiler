# Research: sources/linux/include/soc/fsl/qe/immap_qe.h

## Purpose
Defines the QUICC Engine internal memory map as packed C structures covering the full QE register and MURAM layout. It is the low-level hardware map for QE I-RAM, interrupt controller, communications processor, mux, timers, BRG, SPI, SI, MCC, UCC, UPC, SDMA, debug, RISC special registers, and multi-user RAM.

## Important APIs/Data Structures
The header exposes `QE_IMMAP_SIZE`, many packed register-block structures (`qe_iram`, `qe_ic_regs`, `cp_qe`, `qe_mux`, `qe_timers`, `qe_brg`, `spi`, `si1`, `sir`, `qe_usb_ctlr`, `qe_mcc`, `ucc_slow`, `ucc_fast`, `ucc`, `upc`, `sdma`, `dbg`, `rsp`, and `qe_immap`), and the external MMIO pointer `qe_immr`. Fields are big-endian where hardware registers are word-sized.

## Control Flow
QE platform code maps the internal memory region to `qe_immr`; protocol drivers then access the appropriate sub-blocks for command execution, clock routing, serial interface RAM, UCC operation, SDMA, and MURAM allocations. The structure layout mirrors fixed hardware offsets rather than software object ownership.

## Dependencies
Only active under `__KERNEL__`. Includes `<linux/types.h>` and `<asm/io.h>`, and relies on MMIO annotations and packed structures for exact offsets.

## Integration Points
Included by QE core, UCC, TDM, CPM, and protocol drivers. It is the common register map behind higher-level helpers in `qe.h`, `ucc.h`, `ucc_fast.h`, and `ucc_slow.h`.

## Risks
Any layout change can break hardware register offsets. Packed structures must be accessed with appropriate MMIO accessors and endian conversions. The map is a superset across devices, so not every block or offset is valid on every QE SoC.

## Test/Build Signals
Build signals include PowerPC QE users compiling. Runtime signals include successful `qe_immr` mapping, correct UCC/SI/MURAM offsets, working command and interrupt registers, and stable protocol operation using the mapped register blocks.
