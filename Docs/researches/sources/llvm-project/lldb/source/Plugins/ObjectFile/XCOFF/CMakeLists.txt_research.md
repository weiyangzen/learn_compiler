# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/XCOFF/CMakeLists.txt

## Purpose
This CMake file defines LLDB's XCOFF object-file plugin target for AIX/XCOFF binaries.

## Important APIs and Data Structures
The build API is `add_lldb_library(lldbPluginObjectFileXCOFF PLUGIN ...)`. It compiles `ObjectFileXCOFF.cpp`, links LLVM `BinaryFormat`, `Object`, and `Support`, and links LLDB `lldbCore`, `lldbHost`, `lldbSymbol`, and `lldbTarget`.

## Control flow
CMake creates the plugin target during configuration. Build compiles the XCOFF implementation and links it with LLVM object-file support, enabling runtime creation through LLDB's plugin manager.

## Dependencies
LLVM Object is essential because the implementation wraps `llvm::object::XCOFFObjectFile`. LLVM BinaryFormat supplies XCOFF constants. LLDB libraries supply plugin, module, section, target, and symbol APIs.

## Integration points
The target integrates the `xcoff` object-file plugin into LLDB's plugin set. It provides module specifications and object parsing for XCOFF32 and XCOFF64 inputs.

## Risks
Missing LLVM Object/BinaryFormat linkage would break XCOFF parsing. Changes to XCOFF support in LLVM may require build dependency updates.

## Test/Build Signals
Build signals are successful linkage of `lldbPluginObjectFileXCOFF`. Runtime signals include recognizing XCOFF magic, producing AIX PowerPC/PowerPC64 module specs, and creating sections/symbols from XCOFF object files.
