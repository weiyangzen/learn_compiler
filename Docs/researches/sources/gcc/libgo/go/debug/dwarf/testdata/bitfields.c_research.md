# Research: sources/gcc/libgo/go/debug/dwarf/testdata/bitfields.c

## Purpose
This fixture exists to generate DWARF metadata for a C struct containing bitfields, a zero-length array, and large trailing array storage. The goal is not runtime behavior but type-debugging coverage for `debug/dwarf`.

## Important APIs/Data Structures
The key data structure is `t_another_struct`, which mixes ordinary fields, `int xyz[0]`, a one-bit unsigned field `x:1`, and `long long array[40]`. The global `q2` forces the compiler to emit debug information for the type.

## Control Flow
There is no functional control flow. The file is compiled with the documented `gcc -gdwarf-4 -m64 -c` command so tests can inspect the emitted DIEs, field offsets, and bitfield layout.

## Dependencies
It depends on a GCC toolchain capable of producing DWARF v4 ELF output. There are no headers or library calls beyond the compiler's handling of C layout rules.

## Integration Points
`debug/dwarf` tests likely open the resulting object file and verify that libgo's DWARF reader understands bitfield encodings, flexible or zero-length array edge cases, and aggregate layout details.

## Risks
Bitfield layout is compiler- and ABI-sensitive, so regenerating with a different compiler or flags can change offsets and attributes. Zero-length arrays are also non-portable C extensions, which narrows the valid build environments for the fixture.

## Test/Build Signals
The header comment provides the intended build recipe and output format, which is the strongest signal for how this source is consumed. The absence of `main` and presence of a global instance indicate the real artifact is the debug info, not executable behavior.
