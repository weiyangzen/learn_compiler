# Research: sources/llvm-project/lldb/source/Plugins/UnwindAssembly/CMakeLists.txt

## Purpose
This CMake file defines the plugin kind for LLDB unwind-assembly plugins and includes the concrete plugin subdirectories. It is the build entry point for the `UnwindAssembly` plugin family.

## Important APIs and Data Structures
The only build API used here is `set_property(DIRECTORY PROPERTY LLDB_PLUGIN_KIND UnwindAssembly)`, followed by `add_subdirectory(InstEmulation)` and `add_subdirectory(x86)`. The directory property tags child plugin targets as `UnwindAssembly` plugins.

## Control flow
CMake processing sets the plugin kind before descending into `InstEmulation` and `x86`. Those child directories define the actual plugin libraries.

## Dependencies
This file depends on the LLDB CMake plugin infrastructure understanding `LLDB_PLUGIN_KIND`. It also depends on the existence of the `InstEmulation` and `x86` subdirectories.

## Integration points
The child plugin targets become part of LLDB's plugin build and registration system. Runtime integration is handled by the plugin implementation files under the included subdirectories.

## Risks
If the directory property is removed or changed, child libraries may lose the correct plugin categorization. Removing a subdirectory excludes that plugin from the build.

## Test/Build Signals
The primary signal is CMake configuration and successful construction of the unwind assembly plugin targets. Runtime smoke tests should verify that both `inst-emulation` and `x86` unwind assembly plugins can register.
