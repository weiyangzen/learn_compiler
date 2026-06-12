# Research: sources/llvm-project/cmake/Modules/GetDarwinLinkerVersion.cmake

## Purpose
This module extracts the Darwin linker version from `${CMAKE_LINKER} -v`. Compiler-rt uses it to pass a stable linker-version value into tests on Apple platforms.

## Important APIs/data structures
- Function: `get_darwin_linker_version(variable)`.
- Variables: `CMAKE_LINKER`, `LINK_VERSION`, `LD_V_OUTPUT`, `HAD_ERROR`.
- Uses `execute_process` and regular expressions.

## Control flow
- Runs `sh -c "${CMAKE_LINKER} -v 2>&1 | head -1"`.
- Fails configuration if the linker command returns an error.
- Parses either `ld64-<version>` or a leading numeric version from the first output line.
- Returns the parsed value through `PARENT_SCOPE`.

## Dependencies
- Depends on a POSIX shell pipeline, `head`, and Darwin linker output formats.
- Intended for Apple builds and not a general linker-version parser.

## Integration points
- Included by compiler-rt top-level configuration before setting `COMPILER_RT_DARWIN_LINKER_VERSION`.
- Bridges host linker details into test configuration to avoid compiler/linker version mismatches.

## Risks
- Output format changes can produce an empty version without a fatal error.
- Shell quoting around `CMAKE_LINKER` can be fragile for paths with unusual characters.
- Running external tools during configure can fail in sandboxed or incomplete toolchain environments.

## Test/build signals
- Configure signal: Apple builds print or consume a nonempty host linker version when using non-lld linkers.
- Test signal: compiler-rt Darwin tests run with a linker version matching the configured host linker.
