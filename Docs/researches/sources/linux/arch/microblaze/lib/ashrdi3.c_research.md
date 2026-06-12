# Research: sources/linux/arch/microblaze/lib/ashrdi3.c

## Purpose
Implements signed 64-bit arithmetic right shift as a libgcc replacement helper.

## Important APIs/Data Structures
Defines `long long __ashrdi3(long long u, word_type b)` using `DWunion` from `libgcc.h`.

## Control Flow
The function distinguishes shifts by at least one word from smaller shifts. It preserves sign by propagating the signed high word during right shifts and merging upper bits into the low word as needed.

## Dependencies
Depends on `libgcc.h` unions and exports `__ashrdi3`.

## Integration Points
Called by compiler-generated 64-bit arithmetic on MicroBlaze.

## Risks
Signed right-shift semantics must match compiler expectations exactly or negative 64-bit values will misbehave.

## Test/Build Signals
Build signal is the exported helper symbol.
