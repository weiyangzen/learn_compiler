# Research: sources/linux/drivers/net/ethernet/seeq/sgiseeq.h

## Purpose
- Defines Seeq8003 register layout and command/status/control bit constants used by the SGI Seeq driver.
- Documents the small register-bank view exposed through SGI HPC for Ethernet address, multicast, counters, receive status, and transmit status.

## Important APIs/Data Structures
- `struct sgiseeq_wregs` models writable banked registers for multicast high bytes, frame gap, and control.
- `struct sgiseeq_rregs` models readable collision counters and receive flags.
- `struct sgiseeq_regs` overlays station address, multicast-low registers, writable registers, and readable registers in a union, followed by `rstat` and `tstat`.
- `SEEQ_RSTAT_*` macros describe receive status bits for overflow, CRC, dribble, short frame, end-of-frame, good frame, timeout, endian, DMA state, and buffer overflow.
- `SEEQ_RCMD_*` macros describe receive command bits for disabling receive, enabling interrupts, and receive filtering modes.
- `SEEQ_TSTAT_*` and `SEEQ_TCMD_*` describe transmit status/command bits and register-bank selection.
- `SEEQ_CTRL_*` and `SEEQ_H*` constants describe Seeq control behavior and SGI Hollywood HPC timing/control fields.

## Control Flow
- This header does not execute code; `sgiseeq.c` uses these definitions when initializing the chip, setting the MAC address, selecting receive mode, processing RX/TX errors, and detecting EDLC behavior.
- Receive mode values from this header are stored in `sp->mode` and written to `sregs->rstat` by `seeq_go()`.

## Dependencies
- Assumes volatile MMIO-style register access to the SGI Seeq register window.
- Shared with SGI-specific HPC register definitions from architecture headers used by the source file.

## Integration Points
- `sgiseeq.c` includes this header and maps `struct sgiseeq_regs` onto `hpcregs->eth_ext[0]`.
- Receive status bits feed RX stats in `record_rx_errors()`.
- Transmit command bits are combined into `TSTAT_INIT_SEEQ` and `TSTAT_INIT_EDLC` during initialization.
- Control bits configure EDLC behavior when the source detects EDLC-capable hardware.

## Risks
- The union overlay relies on exact hardware banking behavior and register ordering; incorrect structure layout would corrupt register access.
- Volatile fields avoid some compiler caching, but no accessor abstraction or endianness conversion is present in this header.
- The HPC timing constants are defined here but the source uses literal timing values, so definitions may drift from actual programming.

## Test/Build Signals
- Build validates structure and macro names consumed by `sgiseeq.c`.
- Runtime validation includes successful MAC address programming, receive-mode switching, RX error counters matching hardware status bits, and TX interrupt/error handling based on `SEEQ_TSTAT_*`.
