# Research: sources/llvm-project/lldb/source/Plugins/SystemRuntime/CMakeLists.txt

## Purpose
Defines the system-runtime plugin subtree and allowed dependency policy.

## Important APIs/data structures
Sets `LLDB_PLUGIN_KIND` to `SystemRuntime` and tolerates dependencies on `TypeSystem`. It adds the `MacOSX` subdirectory.

## Control flow
CMake applies directory properties, then descends into the MacOSX system-runtime plugin directory.

## Dependencies
Depends on LLDB plugin CMake infrastructure and the child MacOSX directory. The tolerated `TypeSystem` dependency is needed by runtime recognizers using Clang scratch types.

## Integration points
Enables MacOSX system-runtime support, including frame recognizers such as abort-with-payload.

## Risks
Changing tolerated dependencies can break plugins that need type-system support. Platform handling is delegated to the child directory.

## Test/build signals
Build should include the MacOSX system-runtime plugin subtree where configured. Dependency validation should permit TypeSystem usage.
