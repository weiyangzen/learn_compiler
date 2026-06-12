# Research: sources/linux/arch/alpha/include/asm/err_common.h

## Purpose
This header defines common Alpha machine-check and error-log metadata shared by multiple platform-specific error-handling implementations.

## Important APIs/data structures
- SCB vector constants (`SCB_Q_SYSERR`, `SCB_Q_PROCMCHK`, etc.).
- Logout disposition values (`MCHK_DISPOSITION_*`).
- Error-log class/type constants across header, Regatta, and PAL families.
- `union el_timestamp`: packed timestamp representation.
- `struct el_subpacket`: generic error-log subpacket header with per-type payload unions for system error, system event, halt, logout header, Regatta, and raw cases.

## Control flow
No executable code exists; the header standardizes the on-wire/in-memory structure of Alpha logout/error packets so parsers can dispatch based on class and type.

## Dependencies
- Basic integer types and platform-specific consumers.

## Integration points
- Included by EV7 and other machine-check headers/parsers.
- Provides the class/type taxonomy used when walking logout frames and system event logs.

## Risks
- Structure packing/layout must match firmware-produced records exactly.
- Broad class/type namespace means stale constants can break newer parser logic subtly.

## Test/build signals
- Build validation occurs in machine-check parsing code compiling against these definitions.
- Runtime signals include successful decoding of firmware logout/event packets.
