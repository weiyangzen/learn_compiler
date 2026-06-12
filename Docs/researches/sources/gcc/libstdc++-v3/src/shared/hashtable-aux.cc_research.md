# Research: sources/gcc/libstdc++-v3/src/shared/hashtable-aux.cc

## Purpose
Defines the shared prime-number table used by libstdc++ hash-table internals for bucket sizing and rehash policy calculations.

## Important APIs/Data Structures
The key exported datum is `__detail::__prime_list`, an ABI-stable array of increasing prime sizes with sentinel values. The comments note that the sentinel entry is retained for backward compatibility.

## Control Flow
There is no algorithmic control flow in this translation unit. Its role is to instantiate the constant array so hash-table code elsewhere can reference a single definition at link time.

## Dependencies
The file depends only on surrounding namespace context from the build and on consumers in `std::__detail`/`std::tr1::__detail` hash-table implementations that expect this symbol to exist.

## Integration Points
It integrates with unordered containers and TR1 hash-table machinery that choose bucket counts from this list. Because the table is shared data, ABI compatibility matters more than local implementation complexity.

## Risks
Changing values, order, or sentinel behavior can perturb rehash growth patterns and ABI expectations. The 32-bit/64-bit split also means platform-specific accidental edits can cause hard-to-debug behavioral drift.

## Test/Build Signals
The source has no dg directives. Signal comes from successful linking of unordered-container code and from stable rehash behavior in the broader testsuite.
