# Research: sources/gcc/libiberty/floatformat.c

## Purpose
Defines a descriptor-driven framework for decoding, encoding, and validating many non-host floating-point formats used by debuggers and binary tools.

## Important APIs/Data Structures
Important exports are the many `const struct floatformat` descriptors, plus `floatformat_to_double`, `floatformat_from_double`, and `floatformat_is_valid`. The central data structure is `struct floatformat`, which describes byte order, bit positions, exponent layout, mantissa length, and optional validation hooks.

## Control Flow
Conversion is table-driven: helper routines extract or write bit fields according to the descriptor, then build or decompose a host `double` using exponent/mantissa math. Validation dispatches to format-specific hooks for cases like i387 extended or IBM long double, where bit patterns have additional invariants.

## Dependencies
Depends on `floatformat.h`, `libiberty.h`, `math.h`, and standard memory helpers. The implementation assumes 8-bit bytes and uses host floating-point operations like `frexp` and `ldexp`.

## Integration Points
This is an infrastructure layer for GDB/BFD-style code that must interpret target memory/register bytes independently of the host's native floating-point layout.

## Risks
Round-tripping through host `double` can lose information for wider or exotic formats. The file encodes many target-specific rules, so descriptor mistakes or validation gaps can silently misdecode values.

## Test/Build Signals
The file contains standalone test helpers under test-oriented compilation paths. Build success needs consistent descriptor declarations in `floatformat.h`, but real confidence requires conversion tests across representative bit patterns.
