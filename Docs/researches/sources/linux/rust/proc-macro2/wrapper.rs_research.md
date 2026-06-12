# Research: sources/linux/rust/proc-macro2/wrapper.rs

## Purpose
This file is the implementation backend used when `proc-macro2` can wrap compiler `proc_macro` types. It dynamically chooses compiler-backed values inside procedural macros and fallback values elsewhere.

## Important APIs/data structures
Core enums are `TokenStream::{Compiler,Fallback}`, `LexError::{Compiler,Fallback,CompilerPanic}`, `TokenTreeIter::{Compiler,Fallback}`, `Span::{Compiler,Fallback}`, `Group::{Compiler,Fallback}`, `Ident::{Compiler,Fallback}`, and `Literal::{Compiler,Fallback}`. `DeferredTokenStream` batches appended compiler token trees to avoid repeated bridge calls during `Extend<TokenTree>`.

## Control flow
Most constructors call `inside_proc_macro()` and choose compiler or fallback representations. Conversion and extension methods preserve that representation and call `mismatch(line!())` if compiler and fallback values are mixed in impossible combinations. Compiler tokens are converted from public `TokenTree` through `into_compiler_token`. Span location and subspan methods dispatch to probe modules when cfgs are available and otherwise return placeholders.

## Dependencies
The file depends on `detection::inside_proc_macro`, the fallback implementation, public token enums, probe modules, `proc_macro`, `core` formatting/ranges, `std::ffi::CStr`, and optional `LineColumn`/`PathBuf`.

## Integration points
`lib.rs` imports this file as `imp` under `wrap_proc_macro`. `quote` and `syn` interact with it through public proc-macro2 types. Probe modules feed compiler span support into its `Span` and `Literal` methods. Fallback conversions preserve usability in build scripts, tests, and non-macro binaries.

## Risks
Representation mismatches are fatal panics, so all values combined in an operation must originate from the same runtime mode. Compiler API support varies by toolchain; unavailable span data becomes zero, placeholder paths, or `None`. Deferred compiler token streams must be evaluated before display, iteration, or conversion to avoid losing queued tokens.

## Test/build signals
Build cfgs such as `wrap_proc_macro`, `span_locations`, `proc_macro_span`, `proc_macro_span_file`, and `proc_macro_span_location` select behavior. Runtime correctness is signaled by procedural macro expansion, quote-heavy extension performance, and fallback use outside macro contexts.
