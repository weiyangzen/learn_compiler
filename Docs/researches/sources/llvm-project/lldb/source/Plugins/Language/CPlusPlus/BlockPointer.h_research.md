# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/BlockPointer.h

## Purpose
Declares block pointer formatter entry points for the C++ language plugin.

## Important APIs and Data Structures
- `BlockPointerSummaryProvider(ValueObject &, Stream &, const TypeSummaryOptions &)` formats a block pointer summary.
- `BlockPointerSyntheticFrontEndCreator(CXXSyntheticChildren *, lldb::ValueObjectSP)` creates synthetic children support for block pointers.

## Control flow
The header exposes provider callbacks used by formatter registration code. The implementation decides whether a value can be formatted and how children are synthesized.

## Dependencies
Includes LLDB forward declarations; concrete formatter and value-object types are supplied by the implementation and callers.

## Integration points
Consumed by `CPlusPlusLanguage.cpp` hardcoded formatter registration and implemented by `BlockPointer.cpp`.

## Risks
The API returns a raw `SyntheticChildrenFrontEnd *`, matching LLDB formatter conventions but requiring callers/framework code to manage ownership correctly.

## Test/Build Signals
Compilation verifies callback signatures against formatter registration. Runtime formatter tests for block pointers validate behavior.
