# Research: sources/linux/include/linux/mmc/sdio.h

## Purpose
This header defines SDIO protocol constants: SDIO command opcodes, CMD52/CMD53 argument layouts, R4/R5 response bits, CCCR register addresses, capability bits, speed and drive-strength fields, and Function Basic Register offsets.

## Important APIs/data structures
- Command macros define `SD_IO_SEND_OP_COND`, `SD_IO_RW_DIRECT`, and `SD_IO_RW_EXTENDED`.
- R4/R5 macros identify 1.8 V support, memory presence, CRC/illegal/error/function/out-of-range status, and current I/O state.
- CCCR macros cover SDIO/SD revisions, function enable/ready/interrupt registers, abort, bus interface, card-detect disable, capabilities, CIS pointers, suspend/resume, block size, power, speed, UHS modes, drive strength, and async interrupt extension.
- FBR macros locate per-function interface, power, CIS, CSA, and block-size registers.

## Control flow
SDIO initialization uses CMD5/R4 to detect I/O functions and optional memory. The core uses CMD52 for direct register access and CMD53 for extended byte/block transfers, with argument fields defined here. CCCR and FBR reads populate `sdio_cccr`, `sdio_cis`, and `sdio_func` state and guide bus width, speed, power, interrupts, and block size.

## Dependencies
The header is standalone and is paired with `core.h` for command transport and `sdio_func.h`/`card.h` for decoded function and card state.

## Integration points
SDIO core and function drivers use these constants through APIs declared in `sdio_func.h`. Host capability bits in `host.h` determine whether SDIO IRQ, UHS, and command-during-transfer features can be used.

## Risks
CMD52/CMD53 argument construction must place function number, address, RAW, block mode, increment, and count fields correctly. CCCR register bits vary by SDIO revision; enabling unsupported speed, interrupts, or power features can break devices. Function 0 access has special restrictions that interact with quirks in `card.h`.

## Test/build signals
Runtime coverage should include SDIO-only and combo cards, function enable/disable, CCCR/FBR parsing, byte and block CMD53 transfers, CMD52 direct reads/writes, SDIO IRQs, async interrupt support, bus-width switching, and UHS SDIO modes.
