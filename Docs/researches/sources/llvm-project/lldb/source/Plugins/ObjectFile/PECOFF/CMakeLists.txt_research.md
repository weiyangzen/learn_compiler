# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/PECOFF/CMakeLists.txt

## Purpose
This CMake file defines the PE/COFF object-file plugin target, its generated settings files, and the platform-specific DbgHelp dependency for Windows minidump writing.

## Important APIs and Data Structures
The file sets `DBGHELP_LINK_FILES` to `dbghelp` only on Windows. It runs `lldb_tablegen` three times to generate property definitions, enum definitions, and JSON from `ObjectFilePECOFFProperties.td`. It builds `lldbPluginObjectFilePECOFF` from `ObjectFilePECOFF.cpp`, `PECallFrameInfo.cpp`, and `WindowsMiniDump.cpp`.

## Control flow
CMake first configures the optional Windows system library, then creates TableGen targets. It then defines the plugin library with LLVM components `BinaryFormat`, `Support`, and `TargetParser`, links required LLDB libraries, and adds explicit dependencies on the generated property and enum targets.

## Dependencies
The target depends on LLDB core, host, symbol, and target libraries, LLVM binary-format/support/target-parser components, generated property includes, and optionally Windows `dbghelp`.

## Integration points
Generated property includes are consumed by `ObjectFilePECOFF.cpp` for plugin settings. The plugin target participates in LLDB's object-file plugin registry and exposes PE/COFF parsing, unwind info, and Windows minidump save support.

## Risks
Forgetting the generated target dependencies would produce include-order races. Non-Windows builds must not link `dbghelp`; Windows builds need it for `MiniDumpWriteDump`. Adding new property fields requires regenerating all three TableGen outputs consistently.

## Test/Build Signals
Build signals include successful generation of `ObjectFilePECOFFProperties.inc`, `ObjectFilePECOFFPropertiesEnum.inc`, and JSON, plus successful plugin linkage on Windows and non-Windows hosts. Runtime signals include setting `plugin.object-file.pe-coff` properties and loading PE/COFF files.
