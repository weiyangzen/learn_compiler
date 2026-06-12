# Research: sources/linux/include/soc/fsl/qe/ucc_fast.h

## Purpose
Declares the QUICC Engine UCC Fast programming interface, descriptor status bits, protocol mode enums, initialization parameters, private runtime state, and lifecycle helpers for high-speed UCC protocols such as Ethernet, HDLC, ATM, and POS.

## Important APIs/Data Structures
Macros define 32-bit and 16-bit Rx/Tx buffer descriptor status flags, alignment requirements, FIFO minimums, and receive FIFO sizing. Enums describe protocol mode, transparent Tx/Rx, diagnostic mode, sync length, RTS behavior, Rx/Tx encoding, and CRC length. `struct ucc_fast_info` carries static configuration including UCC/TDM numbers, clocks, syncs, registers, IRQ, mux feature flags, FIFO sizes, protocol mode, and encoding. `struct ucc_fast_private` stores mapped registers, event/mask pointers, enabled/stopped state, FIFO offsets, counters, and MRBLR. APIs initialize, free, enable, disable, handle IRQ, transmit on demand, map UCC number to QE command subblock, and dump registers.

## Control Flow
A protocol driver fills `ucc_fast_info`, calls `ucc_fast_init()`, enables Tx/Rx directions, services interrupts via `ucc_fast_irq()`, optionally forces Tx polling with transmit-on-demand, and disables/frees resources on teardown. Buffer descriptors are owned by hardware/software according to the defined ready/empty/wrap/interrupt bits.

## Dependencies
Includes Linux types, QE memory map/common headers, and UCC common header. It depends on MURAM/FIFO allocation and QE command support implemented elsewhere.

## Integration Points
Used by QE fast UCC protocol drivers, including Ethernet and TDM-related users. It integrates common mux and clock setup with fast UCC register programming and hardware buffer descriptors.

## Risks
Descriptor status macros overlap names with `ucc_slow.h`, so include/use context matters. FIFO sizes and alignment constraints must be respected or hardware DMA may fail. Private state tracks enabled and stopped directions separately; drivers must not assume disable and graceful stop are equivalent.

## Test/Build Signals
Build signals include fast UCC drivers compiling. Runtime signals include successful initialization, allocated virtual FIFOs, interrupts decoded, Tx/Rx frame counters moving, transmit-on-demand reducing latency, and correct command subblock selection for the UCC number.
