# Research: sources/llvm-project/lldb/include/lldb/Host/Config.h.cmake

## Purpose
CMake configuration template for LLDB host feature macros, turning build-system probes into a generated `Config.h` consumed by host headers.

## Important APIs/Data Structures
Defines or undefines preprocessor feature symbols such as library availability, editline behavior, compression/XML support, platform features, and optional dependencies.

## Control Flow
CMake substitutes detected values into this template during configuration. C++ headers include the generated `lldb/Host/Config.h` and compile conditional code based on the macros.

## Dependencies
Depends on CMake configure-time substitution rather than C++ includes. Consumers in this file set include host headers such as `Editline.h` and `XML.h`.

## Integration Points
Controls optional host integrations including editline, libxml, compression, and platform-specific feature branches.

## Risks
A mismatched generated config can compile the wrong ABI or include unavailable system headers. Feature macros are global, so stale CMake cache values can produce confusing host build failures.

## Test/Build Signals
Build signal is successful CMake configure plus compilation of headers that include `Config.h`. Tests are indirect through feature-specific host tests under enabled and disabled configurations.
