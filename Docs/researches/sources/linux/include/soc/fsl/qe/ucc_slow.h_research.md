# Research: sources/linux/include/soc/fsl/qe/ucc_slow.h

## Purpose
Declares the QUICC Engine UCC Slow programming interface for UART, BISYNC, QMC, and related slower protocols. It defines descriptor bits, protocol/encoding enums, initialization parameters, private runtime state, and lifecycle/control functions.

## Important APIs/Data Structures
Macros define Tx/Rx buffer descriptor ownership, wrap, interrupt, protocol-specific status, alignment, and PRAM size. Enums cover slow channel protocol mode, transparent transmit CRC, Tx/Rx oversampling, Tx/Rx encoding, and diagnostic mode. `struct ucc_slow_info` carries UCC number, protocol, clocks, register base, IRQ, masks, memory partition, ring lengths, mux/control flags, max RX buffer length, CRC/mode/diag/oversampling/encoding settings. `struct ucc_slow_private` stores mapped registers, PRAM, BD pointers, queue state, masks, accumulated RX frame, event/mask pointers, and counters. APIs initialize/free, enable/disable, graceful stop/stop/restart Tx, and map UCC number to QE command subblock.

## Control Flow
Drivers allocate and configure PRAM/BD rings through `ucc_slow_init()`, enable Tx/Rx directions, move frames through BD rings, handle event bits from UCCE/UCCM, and use graceful or immediate Tx stop/restart as protocol state changes. Teardown frees MURAM and private resources.

## Dependencies
Includes Linux types, QE memory map/common headers, and UCC common header. It depends on `struct ucc_slow_pram` from `qe.h`, list handling in users, MURAM allocation, and QE command infrastructure.

## Integration Points
Used by QE slow UCC protocol drivers and QMC/TDM support where lower-rate serial protocols run on UCC slow channels.

## Risks
Many descriptor bits are protocol-overloaded, so status decoding must match UART/BISYNC/QMC context. Ring lengths and PRAM alignment must satisfy hardware. Private receive-frame accumulation requires careful lifetime/error handling, and stop/restart commands can race with interrupt processing if not serialized by users.

## Test/Build Signals
Build signals include slow UCC users compiling. Runtime signals include PRAM and BD ring allocation, Tx/Rx enable state matching hardware, correct interrupt masks, graceful stop completion, restart success, and frame/error counters matching traffic.
