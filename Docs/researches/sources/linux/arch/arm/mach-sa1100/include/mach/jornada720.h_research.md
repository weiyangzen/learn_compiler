# Research: sources/linux/arch/arm/mach-sa1100/include/mach/jornada720.h

## Purpose
This header defines the byte-level command protocol used by the HP Jornada 7xx MCU over SSP and exposes the Jornada-specific SSP helper entry points. It is the contract between board-facing clients and the transport implementation in `jornada720_ssp.c`.

## Important APIs/Data Structures
The key API elements are command constants such as `GETBATTERYDATA`, `GETSCANKEYCODE`, `GETTOUCHSAMPLES`, `GETBRIGHTNESS`, and `TXDUMMY`, plus the exported functions `jornada_ssp_start()`, `jornada_ssp_end()`, `jornada_ssp_inout()`, and `jornada_ssp_byte()`. The constants encode both transactional commands and expected sentinel values.

## Control Flow
The header itself is declarative. Runtime flow in consumers is usually: acquire the SSP session with `jornada_ssp_start()`, send command or data bytes with `jornada_ssp_inout()`/`jornada_ssp_byte()`, then release with `jornada_ssp_end()`.

## Dependencies
It depends on `u8` being available from standard kernel includes and on the platform driver in `jornada720_ssp.c` exporting the declared symbols. The command semantics also depend on the external Jornada MCU firmware.

## Integration Points
The direct integration point in this subset is `jornada720_ssp.c`, which implements the declared functions and interprets `TXDUMMY` as the bus idle/data-exchange token. Board drivers for battery, keyboard, or touch support would use these definitions to talk to the MCU.

## Risks
The protocol is byte-oriented and timing sensitive, so stale command constants or misuse of `TXDUMMY` can desynchronize the bus. There is also little type safety around which commands expect follow-up reads versus pure command acknowledgements.

## Test/Build Signals
Build success is straightforward symbol resolution against `jornada720_ssp.c`. Runtime signals are stronger: brightness queries, touch sample retrieval, and keyboard scan-code reads must all round-trip through the defined opcodes.
