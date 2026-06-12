# Research: sources/libunwind/src/hppa/Lregs.c

## Purpose
Instantiates HPPA DWARF-backed register access helpers for the local build.

## Important APIs/Data Structures
Includes `<libunwind.h>` and `Gregs.c`, inheriting `tdep_access_reg()` and `tdep_access_fpreg()`.

## Control Flow
All runtime behavior is inherited from the generic HPPA register-access implementation.

## Dependencies
Depends on `libunwind.h` and `Gregs.c`.

## Integration Points
Makes the HPPA local build expose the same register-access backend used by the generic target code.

## Risks
The wrapper itself is low risk; substantive correctness lives in `Gregs.c`.

## Test/Build Signals
Indirectly validated by local register get/put and resume tests.
