# Research: sources/linux/arch/mips/include/asm/perf_event.h

## Purpose
This header is a deliberate placeholder for the MIPS architecture hook expected by the generic perf infrastructure. It contributes no MIPS-specific declarations of its own; its job is to satisfy include-path expectations from `linux/perf_event.h`.

## Important APIs/Data Structures
The file defines no types, macros, or functions beyond the include guard `__MIPS_PERF_EVENT_H__`.

## Control Flow
There is no runtime control flow. The only behavior is compile-time: when code includes the MIPS perf-event header, preprocessing stops at the guard and contributes an empty architecture layer.

## Dependencies
This header intentionally has no includes. Its only dependency is the convention in the generic perf code that an architecture-specific header exists at this path.

## Integration Points
The integration point is indirect. Generic kernel code can include `asm/perf_event.h` unconditionally on MIPS without having to special-case the architecture. That keeps the include graph consistent even though the implementation lives elsewhere or is unnecessary.

## Risks
The main risk is negative space: developers may assume the header carries MIPS perf definitions when it does not. Any later MIPS-specific perf extension would need to be added carefully so existing code that expects an empty shim does not break.

## Test/Build Signals
The strongest signal is build-oriented: successful inclusion by `linux/perf_event.h` proves the contract. There are no local runtime tests, no declarations to link, and no feature macros that expose partial support.
