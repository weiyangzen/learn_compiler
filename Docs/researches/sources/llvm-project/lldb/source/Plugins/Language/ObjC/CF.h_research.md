# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/CF.h

## Purpose
This header declares the CoreFoundation summary provider entry points implemented by `CF.cpp`. It is the public formatter interface for CF bag, binary heap, bit vector, and absolute time summaries inside the ObjC language plugin.

## Important APIs/data structures
The declarations are `CFBagSummaryProvider`, `CFBinaryHeapSummaryProvider`, `CFBitVectorSummaryProvider`, and `CFAbsoluteTimeSummaryProvider`. Each has the standard LLDB summary callback signature: `ValueObject &`, `Stream &`, and `const TypeSummaryOptions &`.

## Control flow
The header has no runtime control flow. It includes the LLDB summary, stream, and value object types needed for callback signatures and wraps declarations in `lldb_private::formatters`.

## Dependencies
It depends on `lldb/DataFormatters/TypeSummary.h`, `lldb/Utility/Stream.h`, and `lldb/ValueObject/ValueObject.h`. Include guards prevent duplicate declaration in the ObjC plugin build.

## Integration points
Formatter registration code can include this header to bind CF type names to the provider functions. `CF.cpp` supplies the definitions, and `CMakeLists.txt` includes both files in the ObjC language plugin target.

## Risks
The header must stay synchronized with `CF.cpp`; signature drift would break formatter registration or linking. It intentionally exposes only summary providers, not synthetic children.

## Test/build signals
Build failures would surface as missing declarations or unresolved provider symbols. Runtime validation belongs to the `CF.cpp` providers and formatter registration tests.
