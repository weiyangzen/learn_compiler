# Research: sources/linux/arch/mips/include/asm/sibyte/sb1250_uart.h

## Purpose
This header describes the SB1250 dual-UART programming interface. It lets low-level serial code encode character format, parity, channel mode, command operations, clock selection, interrupt status, and input/output pin state for the on-chip DUART.

## Important APIs/Data Structures
The file is a large macro inventory layered on `<asm/sibyte/sb1250_defs.h>`. Key groups cover mode register 1 and 2 fields for bits-per-character, parity mode, stop-bit length, CTS/RTS handling, and loopback/channel mode; command register encodings for RX/TX enable/disable and reset/break operations; status register bits like `M_DUART_RX_RDY`, `M_DUART_TX_EMT`, and framing/parity/overrun errors; baud-rate conversion via `V_DUART_BAUD_RATE(x)`; data register masks; input port and change-status fields; and interrupt status/mask groupings for channel A/B and shared DUART interrupt state.

## Control Flow
There is no executable body, but the macro groups reflect the expected control flow of a UART driver. Software programs mode registers, selects a baud divisor, enables RX/TX in the command register, exchanges bytes through holding registers, and reacts to per-channel/shared interrupt status and error bits. The reset and break-related command encodings also model exceptional control paths such as aborting RX/TX state or starting a line break.

## Dependencies
The header depends on `<asm/sibyte/sb1250_defs.h>` for field-construction helpers and on the SB1250 DUART register map staying stable. Consumers must also understand which symbols apply to register A, register B, or both, because the header itself only labels those relationships in comments.

## Integration Points
Sibyte serial console code, early boot UART setup, and full serial drivers would all integrate through this header. The baud-rate macro and interrupt-status fields are especially central because they bridge generic serial policy with the chip-specific register values that actually drive console I/O and interrupt handling.

## Risks
A wrong mode or command bit can break console availability very early in boot, so correctness matters more than abstraction here. `V_DUART_BAUD_RATE(x)` hard-codes a `100000000` clock assumption, which is a strong coupling to platform clocking. Some values are explicitly reserved or “must be zero,” so reusing bits casually would risk undefined hardware behavior.

## Test/Build Signals
Build signal: successful compilation of Sibyte serial code and constant-folding of baud/divisor expressions. Runtime signals are working early console output, correct byte framing/parity behavior, and stable interrupt-driven RX/TX without persistent overrun, framing, or break-related faults.
