# Research: sources/llvm-project/clang-tools-extra/clangd/index/CanonicalIncludes.h

## Purpose
Declares the small `CanonicalIncludes` helper used at indexing time to choose a stable, user-facing include header for a symbol. It documents why canonical declaration files are not always the right include target, especially for private headers, IWYU-style pragmas, and standard-library implementation headers.

## Important APIs/data structures
`CanonicalIncludes` exposes `mapHeader(llvm::StringRef HeaderPath) const` and `addSystemHeadersMapping(const LangOptions &Language)`. The only stored state is `StdSuffixHeaderMapping`, a pointer to a suffix-to-header map owned by the implementation.

## Control flow
Clients first call `addSystemHeadersMapping()` with language options to activate built-in mappings when appropriate, then call `mapHeader()` to translate an absolute or relative header path to a verbatim include spelling. Empty output means no canonical override was found.

## Dependencies
Includes Clang file and language option headers plus LLVM string containers. It is a declaration-only interface and keeps the actual table hidden in the `.cpp`.

## Integration points
Used by `SymbolCollector` include-header calculation before falling back to framework spelling, self-contained-header checks, or URI spellings.

## Risks
Only const methods are documented as thread-safe. The class does not own the mapping table, so correctness relies on implementation-level static lifetime. Callers must interpret an empty string as "no mapping", not as a valid include.

## Test/build signals
Header builds with the clangd index library. Tests should verify the public methods can be used without exposing the large mapping table and that no mutable operations are used concurrently outside initialization.
