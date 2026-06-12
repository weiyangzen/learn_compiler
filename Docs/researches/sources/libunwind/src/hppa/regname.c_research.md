# Research: sources/libunwind/src/hppa/regname.c

## Purpose
Maps HPPA libunwind register numbers to printable names.

## Important APIs/Data Structures
Defines the static `regname[]` table and exports `unw_regname(unw_regnum_t reg)`.

## Control Flow
The function checks whether `reg` falls inside the table and returns the matching string or `"???"` for out-of-range values.

## Dependencies
Depends on `unwind_i.h` for register-number definitions and `ARRAY_SIZE`.

## Integration Points
Used by debugging output in register access, resume, and other HPPA backend code paths.

## Risks
Low complexity, but incorrect table ordering would make diagnostics misleading and could complicate debugging backend issues.

## Test/Build Signals
Simple runtime checks can confirm representative GPR, FPR, IP, EH, and CFA names map as expected.
