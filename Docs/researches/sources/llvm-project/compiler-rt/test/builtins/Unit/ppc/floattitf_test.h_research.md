# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floattitf_test.h

## Purpose

This header provides the test vectors for `long double __floattitf(__int128_t)`, the signed 128-bit integer to PowerPC IBM double-double conversion. It is data-only support for the corresponding unit-test harness and encodes expected results as separate high and low `double` components rather than as a single `long double` literal.

## Important APIs/Data Structures

- `INIT_U128(HI, LO)`: macro that constructs a 128-bit value from two 64-bit halves by shifting the high half left 64 bits and OR-ing the low half. It casts the high half to `__uint128_t`, then the initializer is stored in an `__int128_t` field.
- `struct testCase`: contains `__int128_t input128`, `double hi`, and `double lo`.
- `tests[]`: ordered array of conversion cases. The entries cover zero, small values, 64-bit boundaries, 128-bit high-half values, signed negative two's-complement patterns, maximum positive signed 128-bit neighborhoods, and many precision/rounding-sensitive bit patterns.
- `static const int numTests`: array length computed from `sizeof(tests) / sizeof(struct testCase)`.

## Control Flow

This header has no executable control flow of its own. Its data drives the including test harness: each `tests` row is loaded, `input128` is passed to `__floattitf`, and `hi`/`lo` are compared against the resulting IBM double-double components. The table order determines the execution order in the harness and therefore determines which failure is reported first.

## Dependencies

The header relies on compiler support for `__uint128_t` and `__int128_t`, hexadecimal floating constants, and 128-bit integer constant construction through shifts and ORs. It assumes it is included in a context where the 128-bit integer types are available; the paired C source includes `<stdint.h>` before this header. It does not include other headers itself.

## Integration Points

The header is integrated by `floattitf_test.c`, which expects the symbols `tests`, `numTests`, and `struct testCase` to exist exactly as declared here. The `hi` and `lo` fields are interpreted as the high and low halves of PowerPC IBM double-double `long double`, so the values are not generic long-double expectations. The data also implicitly documents important edge cases for the compiler-rt PowerPC `floattitf` implementation, including carry into the high double, residual low-double signs, precision boundaries, and signed 128-bit wraparound patterns.

## Risks

Because the header defines non-`extern` storage, including it in more than one translation unit would create separate definitions; the current test pattern includes it in exactly one C file. `INIT_U128` builds unsigned 128-bit bit patterns that are stored in signed `__int128_t`, so entries with the top bit set rely on the compiler's representation behavior for interpreting those bit patterns as negative signed inputs. The expected values are exact high/low component encodings, so they are sensitive to IBM double-double normalization choices and are not portable to IEEE binary128 or x87-style `long double`.

## Test/Build Signals

This file has no standalone lit directives or executable build target. Its signal is indirect: when included by the PowerPC64LE `floattitf_test.c` harness, every row becomes one exact-conversion assertion. A build failure would usually indicate missing 128-bit integer support or syntax issues in the constants; a run failure identifies an implementation mismatch against one of these expected IBM double-double decompositions.
