# Research: sources/llvm-project/lld/include/lld/Common/Version.h

## Purpose
Declares the shared function for obtaining LLD's complete version string.

## Important APIs/Data Structures
`getLLDVersion()` is the public API and `Version.inc` supplies generated version macros or data.

## Control Flow
Drivers call the function for `--version`, `-v`, diagnostics, and compatibility banners.

## Dependencies
Depends on generated `lld/Common/Version.inc` and LLVM `StringRef`.

## Integration Points
Used by frontends including MinGW to print the LLD version and GNU-compatibility message.

## Risks
Generated version data must exist before compilation. User-facing version formatting can affect scripts that inspect tool output.

## Test/Build Signals
Version/help lit tests and successful generated-header builds validate this file.
