# Research: sources/llvm-project/clang-tools-extra/clangd/index/CanonicalIncludes.cpp

## Purpose
Implements canonical include remapping for clangd indexing. The file is dominated by a hand-maintained suffix table that maps implementation, compiler, standard-library, POSIX, and system headers to the header spelling clangd should suggest in completions and include insertion, such as mapping internal `bits/...` headers to public standard headers.

## Important APIs/data structures
The central data is `IncludeMappings`, an array of suffix-to-include spelling pairs. `MaxSuffixComponents` caps suffix probing at three path components. `CanonicalIncludes::mapHeader()` checks a header path against the active suffix map. `CanonicalIncludes::addSystemHeadersMapping()` lazily builds a static `llvm::StringMap<llvm::StringRef>` from `IncludeMappings`.

## Control flow
`addSystemHeadersMapping()` constructs the static map once, asserts uniqueness and suffix-depth assumptions, and enables the mapping only for C++ language options. `mapHeader()` exits when no map is active, then iterates backward over the path, checking progressively larger suffixes until `MaxSuffixComponents` is reached.

## Dependencies
Depends on `CanonicalIncludes.h`, `clang::LangOptions`, `llvm::StringRef`, and `llvm::sys::path` for reverse path iteration.

## Integration points
`SymbolCollector::HeaderFileURICache` uses this logic when deciding `Symbol::IncludeHeaders`. This lets symbols discovered in private standard-library implementation headers advertise public include spellings.

## Risks
The mapping is explicitly hardcoded and incomplete. It is C++-only because some entries would be invalid for C. The path suffix algorithm has a FIXME about Windows behavior, so path-style assumptions are a portability risk.

## Test/build signals
Build coverage should include `clangd` index code. Useful tests should exercise standard-library completion include insertion and direct `mapHeader()` cases for compiler intrinsics, `bits/` headers, and C++ mode gating.
