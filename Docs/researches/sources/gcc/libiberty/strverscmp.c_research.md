# Research: sources/gcc/libiberty/strverscmp.c

## Purpose
Implements version-aware string comparison, allowing numeric runs inside strings to compare by numeric intent rather than raw lexical order.

## Important APIs/Data Structures
Public API: `int strverscmp (const char *s1, const char *s2)`. Important internal data are the symbolic states `S_N`, `S_I`, `S_F`, and `S_Z`, plus the static `next_state[]` and `result_type[]` transition tables that encode the comparison automaton.

## Control Flow
The function advances through both strings while bytes match, updating a state machine that tracks whether it is in normal text, integral digits, fractional digits, or leading-zero fractional digits. On the first mismatch it consults `result_type` to decide whether to return the raw byte difference, a fixed ordering, or to continue comparing the remaining digit-run lengths. This lets `"item99"` sort before `"item100"` while also handling leading-zero special cases such as `"alpha1"` versus `"alpha001"`.

## Dependencies
Includes `libiberty.h` and `safe-ctype.h`. All comparison logic is table-driven inside the file.

## Integration Points
Particularly useful for filename and version sorting in tools that want GNU-style numeric segment handling without a separate parser.

## Risks
The state machine is compact but opaque, so maintenance errors are easy if the transition tables are edited casually. Semantics are byte-oriented and tuned for ASCII digits only. There is no in-file commentary for every table entry, so future changes require care.

## Test/Build Signals
The source comment includes worked examples documenting expected outcomes, but there is no explicit test harness in the listed files.
