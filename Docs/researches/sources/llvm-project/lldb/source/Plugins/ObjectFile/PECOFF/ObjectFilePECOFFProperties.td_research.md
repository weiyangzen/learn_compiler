# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/PECOFF/ObjectFilePECOFFProperties.td

## Purpose
This TableGen file defines user-facing settings for the PE/COFF object-file plugin. The settings control which C++ ABI LLDB assumes when loading PE/COFF modules.

## Important APIs and Data Structures
The file includes `PropertiesBase.td` and defines a property group with `Definition = "objectfilepecoff"` and `Path = "plugin.object-file.pe-coff"`. It declares `ABI`, an enum-valued global setting, and `ModuleABIMap`, a dictionary from module names to enum ABI values. Both use `OptionEnumValues(g_abi_enums)` generated from the C++ enum table in `ObjectFilePECOFF.cpp`.

## Control flow
During the build, `lldb_tablegen` consumes this file to generate property definition includes, property enum includes, and JSON. At runtime, `ObjectFilePECOFF::DebuggerInitialize` creates the settings, and `GetModuleSpecifications` consults these properties to choose the target triple environment.

## Dependencies
The file depends on LLDB's TableGen property schema and the C++ side defining `g_abi_enums`. It is wired to the build through the PE/COFF CMake file.

## Integration points
The generated files are included by `ObjectFilePECOFF.cpp` and populate LLDB settings under `plugin.object-file.pe-coff`. `ModuleABIMap` supports exact, lowercase, `.debug`-stripped, and lowercase-stripped module name matching in the C++ implementation.

## Risks
The enum names in documentation and `g_abi_enums` must remain synchronized. Misconfigured ABI settings can affect C++ layout interpretation for PE/COFF modules. Changes here require TableGen regeneration and compile-time include compatibility.

## Test/Build Signals
Build signals are successful generation of property inc/json outputs. Runtime tests should set `plugin.object-file.pe-coff.abi` and `plugin.object-file.pe-coff.module-abi`, then verify PE/COFF module specs receive expected MSVC or GNU environments.
