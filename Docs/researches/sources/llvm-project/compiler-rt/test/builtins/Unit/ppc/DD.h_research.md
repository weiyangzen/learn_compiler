# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/DD.h

## Purpose
`DD.h` defines a compact representation helper for PowerPC IBM double-double `long double` tests. It lets tests construct or inspect a `long double` as two `double` components named `hi` and `lo`.

## Important APIs/Data Structures
- Include guard `__DD_HEADER` protects the header from repeated inclusion.
- `typedef union DD`: overlays `long double ld` with an anonymous struct containing `double hi` and `double lo`.
- `<stdint.h>` is included, although this header itself does not directly use fixed-width integer types.

## Control Flow
The header has no runtime control flow. Its only behavior is C type definition at compile time.

## Dependencies
- It depends on the target ABI representing `long double` compatibly with two `double` fields for the tests that include it.
- The anonymous struct extension depends on compiler support accepted by the compiler-rt test environment.

## Integration Points
`fixtfdi_test.c` uses `DD input; input.hi = ...; input.lo = ...;` and passes `input.ld` into `__fixtfdi`. This header is therefore the bridge between table-driven high/low double inputs and the runtime conversion builtin's `long double` parameter.

## Risks
- The union assumes a layout contract between `long double` and two doubles; it is meaningful for the intended PowerPC double-double context and risky elsewhere.
- Endianness and ABI layout can affect which physical double is considered high or low.
- Anonymous struct members are convenient but less portable than named struct members.

## Test/Build Signals
There is no standalone test command in the header. Its build signal comes from consumers such as `fixtfdi_test.c` compiling successfully and producing expected conversion results.
