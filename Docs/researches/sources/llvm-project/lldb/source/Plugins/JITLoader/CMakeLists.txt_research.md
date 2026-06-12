# Research: sources/llvm-project/lldb/source/Plugins/JITLoader/CMakeLists.txt

## Purpose
This CMake file defines the top-level LLDB JITLoader plugin directory configuration. It marks child targets as JITLoader plugins, allows tolerated dependencies on object-file plugins, and includes the GDB JIT loader subdirectory.

## Important APIs and Data Structures
The file uses `set_property(DIRECTORY PROPERTY LLDB_PLUGIN_KIND JITLoader)` to classify plugin targets below this directory. `LLDB_TOLERATED_PLUGIN_DEPENDENCIES ObjectFile` allows JIT loader plugins to depend on object-file plugins. `add_subdirectory(GDB)` includes the GDB JIT interface implementation.

## Control flow
During CMake configuration, directory properties are set before descending into `GDB`, so the subdirectory inherits the plugin kind and tolerated dependency policy.

## Dependencies
The only explicit dependency declaration is the tolerated `ObjectFile` plugin dependency. The actual library dependencies are declared in the GDB subdirectory.

## Integration points
This file integrates JITLoader plugins into LLDB's plugin build hierarchy and ensures the GDB JIT loader is included in the build.

## Risks
Any additional JITLoader implementations added later must be included here with another `add_subdirectory`. Directory-level tolerated dependency settings affect all child JITLoader plugins, so future plugin-specific constraints may require refinement.

## Test/Build Signals
Build validation is that CMake descends into the GDB plugin directory and produces the JITLoader plugin targets. Runtime validation belongs to the child plugin tests.
