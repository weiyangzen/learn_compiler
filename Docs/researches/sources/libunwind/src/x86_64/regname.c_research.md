# Research: sources/libunwind/src/x86_64/regname.c

## Purpose
Maps backend register numbers to short printable x86_64 register names.

## Important APIs/Data Structures
`unw_regname()` and its internal `regname[]` table.

## Control Flow
Returns the fixed string for known register numbers from `RAX` through `RIP`; unknown numbers map to `"???"`.

## Dependencies
Uses register numbering from [unwind_i.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/unwind_i.h).

## Integration Points
Referenced by debug output in [Gresume.c](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/Gresume.c) and any API consumer that wants names for diagnostics.

## Risks
The table must stay aligned with the public register numbering; otherwise debug output becomes misleading rather than obviously failing.

## Test/Build Signals
No dedicated test source; failures would mainly show up in diagnostics and verbose test output.
