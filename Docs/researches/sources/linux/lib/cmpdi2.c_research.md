# Research: sources/linux/lib/cmpdi2.c

## Purpose
`cmpdi2.c` provides the libgcc-compatible signed 64-bit comparison helper `__cmpdi2()` for targets that need compiler runtime support inside the kernel.

## Important APIs and Data Structures
- Exported API: `word_type notrace __cmpdi2(long long a, long long b)`.
- Uses `DWunion` from `linux/libgcc.h` to inspect high and low halves.
- Return convention: 0 if `a < b`, 1 if equal, and 2 if `a > b`.

## Control Flow
The helper compares signed high halves first. If they differ, it returns less/greater. If high halves match, it compares low halves as unsigned integers, then returns equal if both halves match.

## Dependencies
The file depends on `linux/libgcc.h` for ABI types, `notrace`, and export support.

## Integration Points
Compiler-generated code can call `__cmpdi2()` on architectures lacking native compare helper lowering. Exporting the symbol allows module code to resolve it as well.

## Risks
- Return values follow libgcc ABI, not normal C `strcmp` style `-1/0/1`.
- Correctness depends on `DWunion` layout matching target endian/word conventions.
- Tracing is disabled with `notrace`, which is appropriate for low-level runtime helpers.

## Test/Build Signals
- Tests should cover negative/positive comparisons, equal values, high-half differences, and low-half unsigned ordering.
- Build on 32-bit targets likely to emit this helper.
