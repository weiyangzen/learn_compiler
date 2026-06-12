# Research: sources/linux/arch/arm/mach-sa1100/jornada720_ssp.c

## Purpose
This file implements the Jornada 7xx MCU transport that runs on top of the generic SA11x0 SSP block. It adds the board-specific byte reversal, GPIO-based session enable/disable, command framing, and a platform driver that validates communication during probe.

## Important APIs/Data Structures
Important exported APIs are `jornada_ssp_reverse()`, `jornada_ssp_byte()`, `jornada_ssp_inout()`, `jornada_ssp_start()`, and `jornada_ssp_end()`. Internally it uses a spinlock plus saved IRQ flags to serialize bus access and relies on the generic `ssp_*` helpers from `ssp.c`.

## Control Flow
Probe first tries `ssp_init()` with interrupt support; on failure it falls back to direct register initialization, flushes the bus, opens an MCU session, and validates the transport by issuing `GETBRIGHTNESS`. Normal transactions poll GPIO10 for readiness, reverse the outgoing byte, perform an SSP write/read, reverse the returned byte, and use `TXDUMMY` rules to distinguish commands from data exchange.

## Dependencies
The driver depends on `mach/jornada720.h` for protocol constants, `asm/hardware/ssp.h` and `ssp.c` for the transport core, and hard-wired GPIO meanings on the Jornada board. It also depends on a platform device named `jornada_ssp`, which `jornada720.c` creates.

## Integration Points
It is the sole implementation behind the Jornada MCU helper prototypes and is expected to be used by touchscreen, keyboard, brightness, battery, or other MCU-facing board drivers. It also demonstrates how board-specific transport policy layers over the generic SSP core.

## Risks
The code is timing sensitive and relies on polling and bit reversal because of board layout quirks. The fallback path programs SSP registers directly, so divergence between the generic core and fallback configuration can cause subtle transport failures.

## Test/Build Signals
Build success requires exported SSP core symbols and the platform device from `jornada720.c`. Runtime signals include successful probe, absence of SSP timeout warnings, and correct round-trip behavior for commands like `GETBRIGHTNESS`.
