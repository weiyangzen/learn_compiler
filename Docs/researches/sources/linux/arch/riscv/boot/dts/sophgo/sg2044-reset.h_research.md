# Research: sources/linux/arch/riscv/boot/dts/sophgo/sg2044-reset.h

## Purpose
This header defines the reset-ID binding constants for the Sophgo SG2044 platform.

## Important APIs/data structures
It exports a large `RST_*` macro set spanning application cores, PIC/TDT, DMA, eFuse, timers, GPIO, storage, UART/SPI, DDR slices, cache-coherence and system-controller blocks, cluster resets, TPSYS blocks, crypto/security engines, mailboxes, and interrupt controllers.

## Control flow
There is no executable flow. The header is meant for DTS preprocessing and symbolic reset specifier construction.

## Dependencies
It depends on DT binding include conventions and on the SG2044 reset controller driver using the exact same index assignments.

## Integration points
SG2044 board DTS files can include this header to express reset dependencies symbolically, while reset drivers interpret the integer IDs at runtime.

## Risks
As with any binding header, the constants form a compatibility contract. A mismatch between DT sources and the reset controller implementation can mis-reset unrelated hardware and be difficult to diagnose.

## Test/build signals
Signals include clean DT compilation and correct runtime behavior of reset consumers on SG2044 hardware.
