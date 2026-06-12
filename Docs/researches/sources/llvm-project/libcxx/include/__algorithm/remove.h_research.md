# Research: sources/llvm-project/libcxx/include/__algorithm/remove.h

## Purpose
Provides classic `std::remove` internals and public overload, compacting values not equal to a target within an iterator range.

## Important APIs/Data Structures
Public surface is `std::remove`.

## Control Flow
implements the scan or mutation loop directly in this header.

## Dependencies
algorithm helpers `__algorithm/find.h`, `__algorithm/find_if.h`; support headers `__utility/move.h`.

## Integration Points
Integrated as a classic `std::` algorithm header under libc++ `__algorithm`; ranges wrappers and the public `<algorithm>` umbrella can include it to share the same core behavior.

## Risks
Classic algorithm wrappers are used by both public `<algorithm>` APIs and ranges wrappers, so behavior changes have broad compatibility impact. Move/assignment ordering matters for overlapping in-place compaction or reversal. Constexpr annotations must remain compatible across configured language modes.

## Test/Build Signals
Build signal is successful inclusion under classic algorithm language modes with `_LIBCPP_HIDE_FROM_ABI`/system-header macro handling. Tests should cover normal, empty, and boundary iterator ranges, plus representative libc++ conformance tests for the named algorithm.
