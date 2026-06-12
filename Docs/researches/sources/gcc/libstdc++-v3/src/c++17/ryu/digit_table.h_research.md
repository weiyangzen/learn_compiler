# Research: sources/gcc/libstdc++-v3/src/c++17/ryu/digit_table.h

## Purpose
Provides a compact two-digit lookup table used to accelerate decimal digit emission in Ryu formatting routines.

## Important APIs/Data Structures
- `DIGIT_TABLE[200]`: contiguous `"00"` through `"99"` character pairs.

## Control Flow
There is no runtime control flow in this header. Callers compute an even index such as `2 * n` or `(n % 100) << 1` and copy two adjacent characters into the output buffer with `memcpy`.

## Dependencies
- Self-contained aside from the include guard.
- Intended for the Ryu formatting emitters in `d2s.c` and `f2s.c`.

## Integration Points
`to_chars` implementations in both the float and double Ryu files use this table to write two digits at a time, reducing divisions and branches in the output stage.

## Risks
- Extremely low algorithmic risk, but any accidental reordering corrupts all formatted output.
- Assumes ASCII digit encoding.

## Test/Build Signals
- The table is static data only; correctness is indirectly validated by any formatting tests covering decimal emission.
