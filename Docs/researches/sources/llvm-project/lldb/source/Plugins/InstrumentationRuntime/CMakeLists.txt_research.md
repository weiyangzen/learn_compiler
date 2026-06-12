# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/CMakeLists.txt

## Purpose
This CMake file is the top-level build entry for LLDB instrumentation runtime plugins.

## Important APIs/data structures
It sets the directory property `LLDB_PLUGIN_KIND` to `InstrumentationRuntime` and adds subdirectories for `ASan`, `ASanLibsanitizers`, `BoundsSafety`, `MainThreadChecker`, `TSan`, `UBSan`, and `Utility`.

## Control flow
When CMake descends into this directory, the plugin kind property applies to child plugin targets. Each `add_subdirectory` pulls in a concrete runtime plugin or shared utility library.

## Dependencies
This file's direct dependencies are the listed subdirectories and LLDB's CMake plugin infrastructure.

## Integration points
It aggregates the runtime plugin family for LLDB's build, ensuring sanitizer/checker plugins and shared utility support are configured together.

## Risks
Removing or renaming a subdirectory here excludes that runtime from the build. The file itself has no feature guards, so platform-specific enablement must be handled elsewhere or inside children.

## Test/build signals
CMake configure should find all listed child directories. A full LLDB build should produce the instrumentation runtime plugins and utility target.
