# Research: sources/llvm-project/lldb/source/Plugins/ABI/SystemZ/CMakeLists.txt

## Purpose
Defines the LLDB SystemZ ABI plugin target. It builds the s390x System V ABI implementation as an LLDB plugin.

## Important APIs/data structures
- `add_lldb_library(lldbPluginABISystemZ PLUGIN ...)` creates the plugin target.
- Source list contains `ABISysV_s390x.cpp`.
- LLVM link components: `Support`, `TargetParser`.
- LLDB link libraries: `lldbCore`, `lldbSymbol`, `lldbTarget`, and `lldbValueObject`.

## Control flow
CMake compiles `ABISysV_s390x.cpp` and links it with the listed components/libraries into the `lldbPluginABISystemZ` plugin artifact.

## Dependencies
`TargetParser` supports architecture selection through LLVM triples. `lldbCore` covers plugin registration, `lldbSymbol` covers unwind/symbol interactions, `lldbTarget` covers process/thread/register APIs, and `lldbValueObject` covers return-value object creation.

## Integration points
This is the build integration point for the `sysv-s390x` ABI plugin. It makes the implementation available to LLDB's plugin loading and ABI selection machinery.

## Risks
Adding dependencies in the implementation without updating this target can cause link failures. Removing `lldbValueObject` or `lldbTarget` would break return extraction and call setup. Since only one source is listed, any future coordinator/helper source must be explicitly added.

## Test/build signals
Primary signal is successful build of `lldbPluginABISystemZ`. Runtime checks should verify `sysv-s390x` registration and absence of missing symbols for target, unwind, and value-object APIs.
