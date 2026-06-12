# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/LibStdcpp.h

## Purpose
Declares libstdc++ formatter summary providers and synthetic frontend creators.

## Important APIs/data structures
Exports string and string_view summaries, smart/unique pointer summaries, variant and ordering summaries, map/vector iterator creators, shared/unique pointer creators, tuple/span/optional/list/bitset creators, and duplicate variant declaration compatibility. Uses StringPrinter element templates for string_view providers.

## Control flow
The header is declaration-only; runtime logic is split across LibStdcpp.cpp, LibStdcppSpan.cpp, LibStdcppTuple.cpp, LibStdcppUniquePointer.cpp, GenericOptional.cpp, GenericList.cpp, and GenericBitset.cpp.

## Dependencies
Includes TypeSynthetic, lldb-forward, StringPrinter, Stream, TypeSummary, and ValueObject.

## Integration points
Registration code uses this header to bind libstdc++ type matchers to the right summary and synthetic providers.

## Risks
Broad declaration surface means signature mismatch can break many formatter registrations. Duplicate or legacy declarations should be kept consistent with implementations.

## Test/build signals
Build signal is successful compilation/linking of all libstdc++ formatter files. Runtime validation should exercise each declared formatter family under libstdc++.
