# Research: sources/linux/drivers/acpi/acpica/accommon.h

## Purpose
`accommon.h` is the umbrella internal include for ACPICA source generation. Its role is to enforce a single, ordered include stack so ACPICA translation units see the same configuration, macros, core types, global declarations, hardware interfaces, and utility declarations.

## Important APIs/Data Structures
The file defines no callable API of its own. Its substantive content is the include order:
- `acpi/acconfig.h`
- `acmacros.h`
- `aclocal.h`
- `acobject.h`
- `acstruct.h`
- `acglobal.h`
- `achware.h`
- `acutils.h`
- `acclib.h` when the system C library is not used

## Control Flow
The control flow is compile-time only. Any ACPICA source that includes `accommon.h` receives a canonical dependency graph, which reduces duplication and prevents per-file include drift.

## Dependencies
This header depends on all of the major ACPICA internal headers it aggregates. The comment explicitly says the include order is important, so the header encodes dependency ordering as part of its contract.

## Integration Points
It is the normal front door for ACPICA `.c` files. That makes it a central integration point between low-level macros, object models, globals, hardware helpers, and utility routines.

## Risks
The primary risk is hidden include-order coupling. If one internal header starts depending on another header that is moved or removed here, large portions of ACPICA can fail to compile or, worse, compile with subtly different declarations.

## Test/Build Signals
The signal is purely build-oriented. Successful compilation of ACPICA sources that include this header validates the dependency ordering. Because it contains no code, failures typically appear as type, macro, or declaration breakage elsewhere.
