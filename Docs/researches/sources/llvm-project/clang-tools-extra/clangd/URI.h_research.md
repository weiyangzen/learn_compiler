# Research: sources/llvm-project/clang-tools-extra/clangd/URI.h

## Purpose
`URI.h` declares clangd's URI value type and extension interface for mapping between protocol URIs, absolute paths, and include spellings.

## Important APIs/data structures
`URI` exposes decoded `scheme()`, `authority()`, `body()`, `toString()`, `create()`, `createFile()`, `parse()`, `resolve()`, `resolvePath()`, and `includeSpelling()`. `URIScheme` declares `getAbsolutePath()`, `uriFromAbsolutePath()`, and optional `getIncludeSpelling()`. `URISchemeRegistry` is the LLVM registry extension point.

## Control flow
Callers parse incoming URI strings into decoded components or create URI objects from absolute paths. Resolution delegates scheme-specific semantics through `URIScheme`; comparison operators order URI objects by decoded components.

## Dependencies
The header depends on LLVM `StringRef`, `Expected`, and `Registry`. Implementations depend on concrete registered schemes, with the built-in file scheme provided in `URI.cpp`.

## Integration points
It is a shared contract for LSP protocol conversion, index locations, background indexing, include-shortening logic, and external repository-aware URI schemes.

## Risks
The class treats everything after the optional authority as an opaque body, so query/fragment-style substructure is not interpreted. Authority requires a body beginning with `/`. Custom schemes must be registered and must handle hint paths consistently.

## Test/build signals
Compilation of users and registry instantiation validate the API. Behavioral signals include stable `toString()` percent encoding, correct path resolution, and custom include spellings where schemes provide them.
