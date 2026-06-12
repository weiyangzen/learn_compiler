# Research: sources/llvm-project/lldb/source/Plugins/ABI/PowerPC/CMakeLists.txt

## Purpose
Defines the LLDB PowerPC ABI plugin target and its build dependencies. It bundles the family coordinator and both 32-bit and 64-bit SysV implementations.

## Important APIs/data structures
- `add_lldb_library(lldbPluginABIPowerPC PLUGIN ...)` creates the plugin library.
- Source list: `ABIPowerPC.cpp`, `ABISysV_ppc.cpp`, and `ABISysV_ppc64.cpp`.
- LLVM link components: `Support`, `TargetParser`.
- LLDB link libraries: `lldbCore`, `lldbSymbol`, `lldbTarget`, `lldbPluginTypeSystemClang`, and `lldbValueObject`.

## Control flow
CMake configures a plugin build target, compiles the three listed sources, and links them with the required LLVM/LLDB libraries. The resulting plugin contains the top-level PowerPC initializer and both concrete ABI registrations.

## Dependencies
`TargetParser` supports triple-based architecture selection. `lldbPluginTypeSystemClang` is needed by the PPC64 implementation's return extraction for Clang record/packed attribute inspection. `lldbValueObject` supports return object creation, while core/target/symbol dependencies cover plugin registration, register contexts, and unwind plans.

## Integration points
This is the build integration point for `ABIPowerPC`, `ABISysV_ppc`, and `ABISysV_ppc64`. It makes the concrete plugin names available as part of one PowerPC ABI plugin artifact.

## Risks
Removing `lldbPluginTypeSystemClang` can break PPC64 linking. Adding new ABI source dependencies without updating `LINK_LIBS` can produce link errors. Excluding `ABIPowerPC.cpp` would remove the family-level initialization path even if concrete source files still compile.

## Test/build signals
Primary signal is successful build of `lldbPluginABIPowerPC`. Runtime checks should verify plugin initialization registers both `sysv-ppc` and `sysv-ppc64`, with no missing symbols from Clang type-system or value-object code.
