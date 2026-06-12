# Research: sources/llvm-project/flang/lib/Semantics/data-to-inits.h

## Purpose
This header defines the public data structures and APIs used to accumulate DATA statement initialization bytes and convert them into semantic initializer expressions.

## Important APIs/data structures
`SymbolDataInitialization` stores initialization state for one symbol. Its `image` member is an `evaluate::InitialImage`; `initializationItems` records byte ranges as `Item` values, marking whether a range is a duplicate identical initialization. `NoteInitializedRange()` overloads record ranges by interval, offset and size, or `evaluate::OffsetSymbol`, merging adjacent compatible ranges.

`DataInitializations` maps `const Symbol *` to `SymbolDataInitialization`. Public functions are `AccumulateDataInitializations()` for parser DATA statement sets, an overload for legacy DATA-style initialization on a single symbol, and `ConvertToInitializers()` for converting accumulated images to symbol initializers.

## Control flow
The header itself only defines range-recording behavior. Accumulation functions are called as DATA statements or legacy initializers are analyzed. After all relevant accumulation, `ConvertToInitializers()` consumes and possibly augments the map, then writes initializer expressions back into semantic symbol details.

## Dependencies
The header includes interval handling, designator folding types, `evaluate::InitialImage`, default kind support, and standard `list`/`map`. It forward declares parser DATA structures, `evaluate::ExpressionAnalyzer`, and semantic `Symbol`.

## Integration points
The map and functions are shared between semantic DATA checking and later initializer construction. `SymbolDataInitialization` is also used by storage association processing in the `.cpp` file to detect overlapping explicit or default initialization.

## Risks
The byte ranges in `initializationItems` must match the byte layout computed elsewhere. Incorrect `isDuplicate` flags can turn an error into a warning or suppress an allowed duplicate. `NoteInitializedRange()` only coalesces with the last item, so callers that need global overlap detection must sort later, as the implementation does.

## Test/build signals
Header behavior is indirectly tested through DATA statement semantics. Focused unit-style coverage could validate range coalescing and duplicate flags, but full confidence requires semantic tests that inspect overlap diagnostics and generated initializer state.
