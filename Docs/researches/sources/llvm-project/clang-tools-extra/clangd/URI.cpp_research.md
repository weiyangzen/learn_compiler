# Research: sources/llvm-project/clang-tools-extra/clangd/URI.cpp

## Purpose
`URI.cpp` implements clangd URI parsing, percent encoding, file URI handling, custom scheme lookup, path resolution, and include-spelling delegation.

## Important APIs/data structures
Key functions are `URI::toString()`, `URI::parse()`, `URI::create()`, `URI::createFile()`, `URI::resolve()`, `URI::resolvePath()`, and `URI::includeSpelling()`. Internal helpers include `FileSystemScheme`, `findSchemeByName()`, `percentEncode()`, `percentDecode()`, `isValidScheme()`, and Windows path detectors.

## Control flow
Creation validates an absolute path, asks the requested or first working registered scheme to produce a URI, and falls back to `file`. Parsing splits the scheme, optional authority, and body, percent-decodes components, then resolution instantiates the matching scheme and asks it for an absolute path.

## Dependencies
The file depends on `URI.h`, clangd logging, LLVM registry instantiation, path utilities, string extras, Twine, errors, and platform path conventions for native/slash conversion.

## Integration points
URI conversion is used across protocol locations, index symbol locations, background index shard resolution, include spelling, and any custom repository URI schemes registered with clangd.

## Risks
Invalid percent escapes are preserved rather than rejected. The built-in file scheme is not registry-backed and has special Windows drive/UNC behavior. `URI::create()` and `resolvePath()` use `llvm_unreachable` for non-absolute paths, so callers must validate before calling.

## Test/build signals
Build validation includes `LLVM_INSTANTIATE_REGISTRY`. Runtime/test signals include round-tripping POSIX, Windows drive, and UNC file paths; rejecting invalid schemes; resolving registered custom schemes; and falling back to `file` when custom schemes cannot encode a path.
