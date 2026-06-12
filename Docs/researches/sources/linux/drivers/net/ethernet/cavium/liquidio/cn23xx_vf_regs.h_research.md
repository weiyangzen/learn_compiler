# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/cn23xx_vf_regs.h

## Purpose
This header defines the CN23XX virtual-function register map for LiquidIO VF support, including VF-local IQ/OQ registers, mailbox registers, interrupt bits, PTP/reset addresses, PCIe config offsets, and MSI-X table macros.

## Important APIs/Data Structures
- VF queue macros derive input queue packet-control, base-address, size, doorbell, instruction-count, output queue packet-control, base-address, size, buffer-info, sent, credit, and interrupt-level registers.
- Bit masks define input queue reset, quiet, ring enable, 64-byte instruction mode, PF/VF/MAC number fields, output queue pointer/endian/ordering modes, and packet interrupt thresholds.
- Mailbox macros define VF mailbox interrupt and PF/VF signature registers.
- Interrupt macros cover packet output, packet input, mailbox, resend, count interrupt enable, and mailbox enable bits.
- MSI-X table macros define address/data/vector-control layout.

## Control Flow
There is no executable control flow. The file is the VF hardware register contract used by CN23XX VF code.

## Dependencies
- Assumes kernel bit macros and integer types are available from including files.
- Used through LiquidIO CSR helpers that access the VF BAR register window.

## Integration Points
- `cn23xx_vf_device.c` uses this header for VF queue reset/setup, interrupt programming, MSI-X dispatch, mailbox setup, and PF/VF identity discovery.
- The PF driver programs fields such as rings-per-VF and PF/VF numbers that the VF reads through these register definitions.

## Risks
- VF register offsets intentionally differ from PF/global offsets; mixing PF and VF macros would target the wrong hardware aperture.
- Field masks for PF/VF/rings-per-VF extraction control queue allocation and must match firmware/PF programming.
- Mailbox bit definitions are part of a PF/VF ABI; changing them can break VF activation and management messages.

## Test/Build Signals
- Compile-time validation comes through `cn23xx_vf_device.c`.
- Runtime validation includes VF queue setup, PF/VF handshake, MSI-X packet interrupts, mailbox interrupt delivery, and correct PF/VF identity reporting.
