# Research: sources/llvm-project/lldb/source/Plugins/ABI/Mips/CMakeLists.txt

## Purpose
Defines the MIPS ABI plugin library target for LLDB. It bundles the MIPS ABI plugin entry code with 32-bit and 64-bit System V ABI implementations.

## Important APIs/data structures
- `add_lldb_library(lldbPluginABIMips PLUGIN ...)` declares the plugin target.
- Source list includes `ABIMips.cpp`, `ABISysV_mips.cpp`, and `ABISysV_mips64.cpp`.
- `LINK_COMPONENTS` lists LLVM components `Support` and `TargetParser`.
- `LINK_LIBS` lists LLDB libraries `lldbCore`, `lldbSymbol`, `lldbTarget`, and `lldbValueObject`.

## Control flow
During configuration, LLDB's CMake helper creates a plugin library named `lldbPluginABIMips`. The listed source files are compiled into the plugin. Link components and LLDB libraries provide the implementation dependencies needed by the source files.

## Dependencies
The target depends on LLVM support and target parsing utilities, matching use of LLVM helpers and triples in the ABI implementations. LLDB dependencies cover plugin registration, symbols/unwind support, target/thread/register APIs, and value-object construction.

## Integration points
This target is the build-level integration point for `ABISysV_mips.cpp` and `ABISysV_mips64.cpp`. It also includes `ABIMips.cpp`, which is outside this work item but is part of the same plugin target and likely coordinates plugin initialization similarly to other ABI families.

## Risks
If a source file gains dependencies outside the current link list, the plugin can compile locally but fail at link time. Removing `TargetParser` would break triple-based architecture selection. Removing `lldbValueObject` would break return-value object creation in both SysV implementations.

## Test/build signals
The key signal is successful build of `lldbPluginABIMips`. Useful checks include verifying the plugin exports and registers both `sysv-mips` and `sysv-mips64`, and that LLDB expression-call tests for MIPS targets link without missing LLDB or LLVM symbols.
