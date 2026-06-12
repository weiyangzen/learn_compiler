# Research: sources/linux/include/trace/events/mdio.h

## Purpose
`mdio.h` defines an MDIO bus access tracepoint with a condition for PHY register reads/writes.

## Important APIs/data structures
- `TRACE_SYSTEM` is `mdio`.
- Trace events: `mdio_access`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- `mdio_access` records bus id, read/write indicator, PHY address, value, and register number.

## Control flow
MDIO core or drivers emit the event for bus transactions, allowing read and write accesses to be observed with register context.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; `MII_BUS_ID_SIZE` and MDIO values come from MDIO/PHY call sites.

## Integration points
Used by network PHY diagnostics to trace register access during probing, link changes, and driver operations.

## Risks
Frequent polling of PHY registers can generate many events; raw register numbers/values need PHY datasheet context.

## Test/build signals
Build signal is MDIO tracepoint compatibility; runtime signal is `events/mdio/mdio_access` during PHY register operations.
