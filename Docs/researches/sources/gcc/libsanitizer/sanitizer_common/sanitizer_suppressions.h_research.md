# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_suppressions.h

## Purpose
This header declares the common suppression data model and parsing/matching interface. It is the public contract used by sanitizer components that support user-provided suppressions.

## Important APIs/Data Structures
`Suppression` stores the suppression `type`, template string, atomic `hit_count`, and `weight`. `SuppressionContext` owns the configured suppression-type list and exposes parsing, matching, counting, lookup, and matched-entry enumeration methods.

## Control Flow
The header itself is declarative. It makes clear that a context is created with a fixed set of supported suppression types and then used to parse and match suppressions over time.

## Dependencies
It depends on common sanitizer types, atomics, and internal definitions. Actual wildcard semantics and file loading live in the implementation file.

## Integration Points
This contract is reused across different sanitizers and suppression categories without embedding tool-specific logic here. The atomic hit count lets reporting code gather matches without a separate side table.

## Risks
The header does not say who increments `hit_count`, so correct reporting depends on external callers remembering to do it. The fixed `kMaxSuppressionTypes` cap means a tool with many categories must stay within a hard limit.

## Test/Build Signals
Build validation is simple, but API tests should exercise context initialization with varying type counts and verify that matched suppressions can be enumerated later.
