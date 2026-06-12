# Research: sources/libunwind/src/hppa/Lstep.c

## Purpose
Instantiates the HPPA frame-stepping implementation for the local build.

## Important APIs/Data Structures
Includes `<libunwind.h>` and `Gstep.c`, exposing `unw_step()`.

## Control Flow
All substantive stepping logic, including DWARF and signal-frame fallback, comes from `Gstep.c`.

## Dependencies
Depends on `libunwind.h` and the included implementation.

## Integration Points
This wrapper provides the local library’s fundamental frame-advance primitive on HPPA.

## Risks
No distinct logic here; risk is inherited from the included stepper implementation.

## Test/Build Signals
Indirectly validated by HPPA backtrace and signal-frame unwinding tests.
