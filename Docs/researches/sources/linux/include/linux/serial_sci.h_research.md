# Research: sources/linux/include/linux/serial_sci.h

## Purpose
`serial_sci.h` defines the platform-facing configuration for SuperH and related SCI/SCIF/IRDA/HSCIF serial ports. It supplies serial control register bits, an enumeration of register layout types, optional pin initialization callbacks, and platform data consumed by SCI serial drivers.

## Important APIs/data structures
- `SCSCR_*` macros define transmit/receive interrupt enables, transmit/receive enables, receive error and timeout interrupt enables, and clock enable bits.
- The anonymous enum lists register layout identifiers such as `SCIx_SCI_REGTYPE`, `SCIx_SCIFA_REGTYPE`, `SCIx_SH4_SCIF_REGTYPE`, `SCIx_HSCIF_REGTYPE`, and `SCIx_RZV2H_SCIF_REGTYPE`.
- `struct plat_sci_port_ops` provides an optional `init_pins(struct uart_port *, unsigned int cflag)` hook.
- `struct plat_sci_port` stores hardware type, `UPF_*` flags, sampling rate, initial `scscr`, an optional register-type override, and platform operations.

## Control flow
The header has no executable logic beyond definitions. Platform code describes each SCI port with `plat_sci_port`; the serial driver chooses register access tables from `regtype`, initializes the serial control register from `scscr`, applies `flags`, and may call `ops->init_pins()` when termios control flags require pin mux or electrical changes.

## Dependencies
It includes `linux/bitops.h`, `linux/serial_core.h`, and `linux/sh_dma.h`. `serial_core.h` supplies `struct uart_port` and `upf_t`; `sh_dma.h` connects SCI platform descriptions to SuperH DMA-capable serial operation.

## Integration points
The file bridges SuperH/Renesas platform data with the generic serial core and SH DMA definitions. SCI drivers use it to identify register maps, configure SCSCR, choose sampling behavior, and run platform-specific pin setup.

## Risks
Incorrect `regtype` selection can make the driver access incompatible register layouts. `scscr` bits are not uniformly supported across all parts, so setting receive error or timeout interrupts on unsupported hardware may be ineffective or wrong. Pin initialization depends on `cflag`; stale or incomplete platform hooks can break flow-control or serial mode setup.

## Test/build signals
Compiler coverage comes from SCI drivers and platform definitions. Runtime signals include successful probing of each register type, correct TX/RX enablement, interrupt behavior for receive/error/timeout conditions, DMA-assisted transfer paths when enabled, and termios changes that exercise `init_pins()`.
