# Research: sources/llvm-project/clang-tools-extra/clangd/xpc/README.txt

## Purpose
Documents the contents and platform guard for clangd's XPC directory.

## Important APIs/data structures
Mentions the XPC transport layer, XPC framework wrapper, XPC test client, and `CLANGD_BUILD_XPC`.

## Control flow
No executable control flow; it is a short orientation document.

## Dependencies
States that the whole directory is macOS-only and guarded by `CLANGD_BUILD_XPC`.

## Integration points
Serves as developer-facing context for the build files and XPC-specific sources in this directory.

## Risks
If build guards drift from this documentation, non-macOS users may encounter unsupported XPC headers or targets.

## Test/build signals
The practical signal is that XPC targets are only configured when `CLANGD_BUILD_XPC` is enabled on macOS.
