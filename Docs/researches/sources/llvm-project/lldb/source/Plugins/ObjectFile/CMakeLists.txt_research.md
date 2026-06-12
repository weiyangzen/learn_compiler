# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/CMakeLists.txt

## Purpose
This CMake file organizes LLDB object-file plugins and marks descendants with the `ObjectFile` plugin kind.

## Important APIs/data structures
It uses `set_property(DIRECTORY PROPERTY LLDB_PLUGIN_KIND ObjectFile)` and includes subdirectories for Breakpad, COFF, ELF, JSON, Mach-O, Minidump, PDB, PECOFF, XCOFF, Placeholder, and wasm.

## Control flow
The plugin-kind property is set once, then CMake descends into each object-file plugin directory so child `add_lldb_library(... PLUGIN)` calls inherit the correct classification.

## Dependencies
It depends on the presence of all listed subdirectories and LLDB's plugin CMake infrastructure.

## Integration points
This is the root build aggregator for LLDB object-file format readers. The subset files for Breakpad, COFF, and ELF are only part of the broader plugin set included here.

## Risks
Changing this list can silently add or remove object-file format support. Plugin kind must be set before child inclusion to preserve generated registration metadata.

## Test/build signals
CMake configure should discover all listed plugins. Build failures in child object-file plugins surface through this parent directory.
