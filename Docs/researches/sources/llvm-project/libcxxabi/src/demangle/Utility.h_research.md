# Research: sources/llvm-project/libcxxabi/src/demangle/Utility.h

## Purpose
`Utility.h` provides support classes used by the demangler AST printer. Its central component is `OutputBuffer`, the mutable output stream into which demangled AST nodes write their left and right spelling. It also provides `ScopedOverride`, an RAII helper for temporary parser/printer state changes.

## Important APIs/Data Structures
`OutputBuffer` owns or extends a raw `char*` buffer with `CurrentPosition` and `BufferCapacity`. It supports construction from an existing buffer plus size, construction from a size pointer, or default empty construction. It is non-copyable and grows with `std::realloc`.

Important writing APIs include `operator+=(std::string_view)`, `operator+=(char)`, `operator<<` overloads for strings/chars/integral types, `prepend`, `insert`, `setCurrentPosition`, `back`, `empty`, `getBuffer`, `getBufferEnd`, `getCurrentPosition`, and `getBufferCapacity`.

`OutputBuffer::printLeft(const Node&)` and `printRight(const Node&)` are virtual hooks. The default inline definitions live in `ItaniumDemangle.h` after `Node` is complete and call `Node::printLeft`/`printRight`.

`notifyInsertion` and `notifyDeletion` are virtual observer hooks for subclasses tracking position-sensitive state.

`CurrentPackIndex`, `CurrentPackMax`, and `TemplateTracker` carry print-time state for parameter-pack expansion and template-argument parenthesis handling.

`ScopedOverride<T>` saves a referenced variable's original value, assigns a temporary value, and restores the original in its destructor.

## Control Flow
Writing into `OutputBuffer` calls `grow(N)` before copying bytes. `grow` computes the required capacity, adds hysteresis, doubles the current capacity, and reallocates. Failure aborts.

Integral printing routes through `writeUnsigned`, which renders decimal digits into a local fixed-size array and appends the resulting view. Signed overloads pass an `isNeg` flag.

`prepend` and `insert` move existing output with `memmove`, copy new bytes, update `CurrentPosition`, and notify observers. `setCurrentPosition` calls `notifyDeletion` before truncating or repositioning.

`printOpen` and `printClose` update `TemplateTracker.ParenDepth` when inside template arguments, then emit the delimiter. This lets expression printing know whether a `>` or `>>` needs extra parentheses inside template argument lists.

## Dependencies
The file includes `DemangleConfig.h`, C headers for integer and memory operations, `<array>`, `<limits>`, and `<string_view>`. It forward-declares `Node` to avoid including the large demangler header.

`OutputBuffer` is tightly coupled to `Node` but avoids a direct include cycle by having the default `printLeft`/`printRight` definitions supplied later in `ItaniumDemangle.h`.

## Integration Points
Every demangler AST node prints through `OutputBuffer`. Custom demangling clients can subclass it to track insertions/deletions or intercept node printing while preserving the normal node formatting.

`ParameterPack`, `ParameterPackExpansion`, template-argument nodes, and expression nodes depend on `CurrentPackIndex`, `CurrentPackMax`, and `TemplateTracker` for correct output.

The file is part of the libc++abi canonical demangle set copied into LLVM's demangle include tree.

## Risks
`grow` uses `std::realloc` on the buffer it receives. Callers must provide buffers that are compatible with `realloc` or pass null/default state; stack/static buffers would be unsafe if growth occurs.

`getBufferEnd` returns `Buffer + CurrentPosition - 1`, so callers must avoid using it when the buffer is empty.

`operator<<(long long)` uses `std::abs(N)` before casting, which is sensitive to the minimum signed value edge case in general C++ arithmetic.

Observer subclasses must handle insertion/deletion notifications consistently or printed state can become inaccurate when parameter-pack expansion erases output or nodes insert text at the front.

## Test/Build Signals
Build signals include successful inclusion from `ItaniumDemangle.h` and availability of the local demangle namespace macros. Runtime signals are demangle output correctness for complex declarators, template arguments, parameter packs, string-literal reconstruction, and expression parenthesization. Memory-growth behavior is exercised by long demangled names that exceed the initial output capacity.
