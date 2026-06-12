# Research: sources/llvm-project/lldb/source/Plugins/Process/minidump/CMakeLists.txt

## Purpose
Defines the LLDB `lldbPluginProcessMinidump` target, including parser, process, thread, and architecture-specific register-context sources.

## Important APIs/data structures
- Source files include minidump type/parser implementations, ARM/ARM64/x86 register context converters, `ProcessMinidump.cpp`, and `ThreadMinidump.cpp`.
- Links LLVM BinaryFormat, Object, and Support components.
- Links LLDB Core, Target, Utility, ProcessUtility, ELF core process utility, and ObjectFilePlaceholder plugins.

## Control flow
CMake compiles this target during LLDB build configuration and supplies the libraries needed for minidump parsing, placeholder module creation, and reuse of POSIX core register contexts.

## Dependencies
The dependency list mirrors implementation use of LLVM minidump object APIs, LLDB process utilities, ELF-core register helpers, and placeholder object files.

## Integration points
Produces the plugin registered as `minidump` by `ProcessMinidump::Initialize`. The target includes all architecture register contexts supported by `ThreadMinidump::CreateRegisterContextForFrame`.

## Risks
If a new architecture is added in code but not added here, builds will omit it. Missing ProcessUtility or ObjectFilePlaceholder links can break register conversion or fallback module creation.

## Test/build signals
A successful build of `lldbPluginProcessMinidump` is the main signal. Runtime tests should load minidumps across x86, x86_64, ARM, and ARM64 and verify placeholder modules and thread registers.
