# Research: sources/llvm-project/lldb/source/Plugins/SyntheticFrameProvider/CMakeLists.txt

## Purpose
Defines the synthetic frame provider plugin subtree.

## Important APIs/data structures
Contains a single `add_subdirectory(ScriptedFrameProvider)` directive.

## Control flow
CMake descends into the scripted frame provider plugin directory to build the plugin.

## Dependencies
Depends on the child CMake file for actual library declaration and links.

## Integration points
Enables scripted synthetic frame provider support in LLDB's plugin build.

## Risks
Removing or changing this entry disables the only synthetic frame provider in this subtree.

## Test/build signals
Builds should include `lldbPluginScriptedFrameProvider` when this directory is processed. Plugin registration tests should see `ScriptedFrameProvider`.
