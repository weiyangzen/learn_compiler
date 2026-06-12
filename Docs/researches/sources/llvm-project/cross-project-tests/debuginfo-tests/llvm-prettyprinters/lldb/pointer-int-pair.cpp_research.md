# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/llvm-prettyprinters/lldb/pointer-int-pair.cpp

## Purpose

`pointer-int-pair.cpp` is an LLDB pretty-printer fixture for `llvm::PointerIntPair`. It creates simple, void-pointer, nested, and enum-tagged pairs so debugger formatters can verify pointer and low-bit integer decoding.

## Important APIs/Data Structures

- `llvm::PointerIntPair<float *, 1, bool>` tests a typed pointer plus boolean bit.
- `llvm::PointerIntPair<void *, 1, bool>` tests untyped pointer handling.
- `llvm::PointerIntPair<llvm::PointerIntPair<void *, 1, bool>, 1, bool>` tests nested pair formatting.
- `llvm::PointerIntPair<S *, 2, E>` tests enum values stored in two low bits.

## Control Flow

`main()` initializes stack objects, creates several `PointerIntPair` locals, and stops at the first `Break here`. It then mutates `enum_pair` with `setPointerAndInt(&s2, E::Case3)` and stops again so the debugger can compare before and after states.

## Dependencies

The file depends on `llvm/ADT/PointerIntPair.h` and C `puts`. It relies on pointer alignment for the number of low bits requested by the pair template.

## Integration Points

The fixture integrates with LLDB data formatter tests that inspect locals at each marker. The enum and nested cases cover formatter paths that need template argument and packed-storage interpretation.

## Risks

Changing stack object alignment, template parameters, or enum values can invalidate expected pretty-printer output. Optimized builds may remove locals unless the debugger test compiles with appropriate debug settings.

## Test/Build Signals

The associated lit `.test` should stop at both `Break here` calls and verify formatted pointer/int values. Runtime success alone is weak; the meaningful signal is LLDB presentation before and after `setPointerAndInt`.
