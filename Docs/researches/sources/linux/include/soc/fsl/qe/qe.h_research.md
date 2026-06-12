# Research: sources/linux/include/soc/fsl/qe/qe.h

## Purpose
Declares the common QUICC Engine API, clocks, MURAM allocation helpers, PIO configuration, firmware upload structures, buffer descriptors, command constants, and protocol register bits shared by QE drivers.

## Important APIs/Data Structures
Important APIs include `qe_reset()`, CPM/MURAM allocation/address/DMA helpers, QE PIO configuration helpers, firmware upload/query functions, USB clock setting, and `qe_clock_is_brg()`. Data structures include `qe_pio_regs`, `qe_firmware`, `qe_microcode`, `qe_firmware_info`, `qe_bd`, `qe_timer_tables`, `qe_fltr_tad`, and `ucc_slow_pram`. The header also defines QE clocks, communication directions, command/subblock/protocol constants, BRG/timer/SDMA/IRAM/UPC/UCC masks, and alignment constants.

## Control Flow
QE users reset hardware, allocate MURAM for parameter RAM or BD rings, configure parallel I/O pins and clocks, issue QE commands with subblock/protocol encodings, optionally upload microcode firmware, and then run UCC or other protocol engines using shared register definitions.

## Dependencies
Active under `__KERNEL__`. Includes Linux compiler, genalloc, spinlock, errno, err, OF/address, types, and the local CPM and QE memory-map headers. Many APIs compile to stubs returning `-ENOSYS` or no-op when CPM/QUICC support is disabled.

## Integration Points
Central integration point for QE protocol drivers, CPM compatibility code, UCC fast/slow setup, TDM/QMC support, firmware loading, and MURAM management.

## Risks
MURAM offsets, alignment, and fixed allocations must be managed carefully to avoid overlapping hardware buffers. Command encodings combine subblock, protocol, serial number, and opcode bits, so mistakes can affect the wrong engine. Firmware structures are packed binary ABI and require endian handling and CRC/layout validation by implementation code.

## Test/Build Signals
Build signals include QE drivers compiling with enabled and disabled configs. Runtime signals include QE reset, successful MURAM allocations and DMA translations, firmware upload success or clean `-ENOSYS`, correct BRG/clock routing, and protocol engines responding to QE commands.
