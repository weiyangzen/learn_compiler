# Research: sources/llvm-project/lldb/source/Plugins/Trace/CMakeLists.txt

## Purpose
Configures LLDB Trace plugin subdirectories and the Intel Processor Trace build option. It establishes the CMake plugin kind for children under `Plugins/Trace`.

## Important APIs/data structures
- `set_property(DIRECTORY PROPERTY LLDB_PLUGIN_KIND Trace)`: marks child plugin targets as Trace plugins.
- `option(LLDB_BUILD_INTEL_PT ... OFF)`: controls whether the Intel PT plugin implementation is built.
- `add_subdirectory(common)` and `add_subdirectory(intel-pt)`: includes shared and Intel PT trace code.

## Control flow
CMake sets directory metadata, declares a disabled-by-default Intel PT option, and unconditionally processes both subdirectories. The Intel PT subdirectory performs its own early return if the option is off.

## Dependencies
Depends on LLDB's build system conventions for plugin kind propagation. The Intel PT option influences later dependency requirements for libipt include and library paths.

## Integration points
This file is the parent build entry for the common trace support library and the Intel PT trace plugin. It connects trace-related targets to the wider LLDB plugin build.

## Risks
Because `intel-pt` is always added as a subdirectory, its CMake must remain safe when Intel PT support is disabled. Changing the option default or plugin kind impacts packaging and plugin discovery.

## Test/build signals
Build signals include `lldbPluginTraceCommon` always being configured and Intel PT tablegen targets being generated even when the plugin library itself may not be built. Enabling `LLDB_BUILD_INTEL_PT` should require valid libipt configuration.
