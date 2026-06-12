# Research: sources/llvm-project/lldb/source/Plugins/SymbolVendor/CMakeLists.txt

## Purpose
Defines the symbol-vendor plugin build tree for LLDB.

## Important APIs/data structures
Sets `LLDB_PLUGIN_KIND` to `SymbolVendor` and permits plugin dependencies on object-file plugins. It adds ELF, PECOFF, and wasm unconditionally, and MacOSX only on Darwin.

## Control flow
CMake processes symbol vendor subdirectories, applying the plugin-kind and acceptable-dependency directory properties to child plugins.

## Dependencies
Depends on LLDB's plugin CMake infrastructure and object-file plugin dependency policy. Darwin gating controls whether the Mach-O/dSYM vendor is built.

## Integration points
The built symbol vendors are registered with the plugin manager and selected for modules based on object-file format.

## Risks
Incorrect platform gating or dependency policy can break builds or prevent vendors from using the object-file plugins they inspect.

## Test/build signals
Builds should include the vendors expected for the target platform. Plugin registration tests should verify ELF, PECOFF, wasm, and Darwin MacOSX availability as appropriate.
