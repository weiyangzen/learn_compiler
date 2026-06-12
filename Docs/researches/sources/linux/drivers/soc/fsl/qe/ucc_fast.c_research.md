# Research: sources/linux/drivers/soc/fsl/qe/ucc_fast.c

## Purpose
This file implements the UCC Fast helper layer for QUICC Engine clients such as fast networking devices. It initializes fast UCC registers, MURAM virtual FIFOs, clock muxing, interrupt masks, and provides enable, disable, transmit-on-demand, dump, and cleanup helpers.

## Important APIs and Data Structures
Exported functions are `ucc_fast_dump_regs`, `ucc_fast_get_qe_cr_subblock`, `ucc_fast_transmit_on_demand`, `ucc_fast_enable`, `ucc_fast_disable`, `ucc_fast_init`, and `ucc_fast_free`. The main caller-provided configuration is `struct ucc_fast_info`; the allocated runtime state is `struct ucc_fast_private`, which stores register mappings, FIFO offsets, interrupt register pointers, and enabled/stopped state.

## Control Flow
`ucc_fast_init` validates UCC number, max RX buffer alignment, and FIFO thresholds, allocates private state, maps UCC registers, sets UCC type to fast, assembles GUMR from configuration flags, allocates TX and RX virtual FIFOs from QE MURAM, writes FIFO registers, configures grant, breakpoint, TSA/NMSI mode, clock and TDM sync routing, sets interrupt masks, clears pending UCC events, and returns the private handle. Enable/disable toggle GUMR TX/RX bits. Cleanup frees MURAM regions, unmaps registers, and frees the handle.

## Dependencies
It depends on QE MURAM allocation, UCC common mux helpers, big-endian I/O, and structures/constants from `ucc_fast.h`, `ucc.h`, and QE headers. Optional behavior is affected by `CONFIG_UGETH_TX_ON_DEMAND` and local `STATISTICS` guards.

## Integration Points
Fast UCC device drivers call this during probe and retain the returned private structure for register access and runtime enablement. Clock and TSA settings propagate through helpers in `ucc.c`. Firmware or protocol drivers may use the QE command subblock mapping.

## Risks
Resource cleanup must handle partially initialized FIFO offsets and mapped registers. Incorrect FIFO threshold alignment or size creates immediate `-EINVAL` failures. The init path calls multiple mux helpers but does not always distinguish all failure causes beyond generic illegal clock values. Register dumps expose raw hardware state and are diagnostic only.

## Test and Build Signals
Compile with QE fast UCC clients and verify exported symbols. Runtime tests should validate successful init/free cycles, bad alignment rejection, unsupported clock rejection, correct MURAM allocation/free accounting, and TX/RX enable bits toggling in GUMR.
