# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_stacktrace_printer.h

## Purpose
This header declares the stack-trace rendering interface and the default formatted implementation. It separates formatting policy from unwind and symbolization logic.

## Important APIs/Data Structures
`StackTracePrinter` declares `GetOrInit`, `StripFunctionName`, `RenderFrame`, `RenderNeedsSymbolization`, `RenderSourceLocation`, `RenderModuleLocation`, and `RenderData`. `FormattedStackTracePrinter` overrides frame/data rendering and documents every supported placeholder in the format language.

## Control Flow
There is little runtime logic in the header beyond virtual dispatch contracts. The extensive placeholder documentation is the key contract that downstream formatting and user flags rely on.

## Dependencies
It depends on common sanitizer types and `sanitizer_symbolizer.h` for `AddressInfo` and `DataInfo`. Concrete allocation and initialization happen in the `.cpp`.

## Integration Points
Any runtime path that wants to render stack frames or global-variable metadata uses this interface. The header is the contract shared by the formatted printer and optional markup printer implementations.

## Risks
The interface uses `UNIMPLEMENTED()` instead of pure virtuals because the runtimes cannot rely on `__cxa_pure_virtual`, so accidental direct use fails at runtime instead of compile time. Formatting semantics are string-driven, which makes mismatch between docs and implementation a maintenance risk.

## Test/Build Signals
The main build signal is successful linkage of at least one concrete implementation. Tests should validate that documented placeholders correspond to real output fields.
