# Research: sources/llvm-project/clang-tools-extra/clangd/TidyProvider.h

## Purpose
`TidyProvider.h` declares clangd's clang-tidy option-provider abstraction and helper factories for composing tidy configuration.

## Important APIs/data structures
`TidyProvider` is a stateful `unique_function` mutating `tidy::ClangTidyOptions` for a filename, while `TidyProviderRef` is the non-owning equivalent. The header declares provider factories, `combine()`, `getTidyOptionsForFile()`, `isRegisteredTidyCheck()`, and `isFastTidyCheck()`.

## Control flow
Callers create one or more providers, combine them in precedence order, then request options for a file. Query helpers inspect the linked clang-tidy registry and the generated fast-check table.

## Dependencies
The header depends on clang-tidy option types, clangd `ThreadsafeFS`, LLVM function wrappers, string refs, vectors, strings, and optionals through declarations and signatures.

## Integration points
It is included by clangd diagnostics/configuration code that needs to build tidy options without depending on the implementation details of `.clang-tidy` file traversal or module registry enumeration.

## Risks
Provider order is semantically important because later providers append or overwrite selected fields. `isRegisteredTidyCheck()` has preconditions excluding empty names, globs, comma lists, and disabled-check prefixes.

## Test/build signals
Compilation of tidy diagnostics code validates the contract. Behavioral signals are expected merged options for representative files and correct fast/registered check classification.
