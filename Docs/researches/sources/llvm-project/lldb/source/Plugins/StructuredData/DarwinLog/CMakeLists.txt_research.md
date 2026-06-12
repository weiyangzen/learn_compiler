# Research: sources/llvm-project/lldb/source/Plugins/StructuredData/DarwinLog/CMakeLists.txt

## Purpose

`StructuredData/DarwinLog/CMakeLists.txt` builds the DarwinLog structured-data plugin and generates its property definition artifacts from TableGen input.

## Important APIs/data structures

- `lldb_tablegen(StructuredDataDarwinLogProperties.inc -gen-lldb-property-defs ...)` generates property definitions.
- `lldb_tablegen(StructuredDataDarwinLogPropertiesEnum.inc -gen-lldb-property-enum-defs ...)` generates property enum definitions.
- `lldb_tablegen(StructuredDataDarwinLogProperties.json -dump-json ...)` generates JSON property metadata.
- `add_lldb_library(lldbPluginStructuredDataDarwinLog PLUGIN StructuredDataDarwinLog.cpp ...)` defines the plugin library target.
- `LINK_LIBS` includes `lldbBreakpoint`, `lldbCore`, `lldbHost`, `lldbInterpreter`, and `lldbTarget`.
- `add_dependencies()` ensures the plugin target waits for the generated property headers.

## Control flow

CMake first declares three TableGen outputs from `StructuredDataDarwinLogProperties.td`. It then defines the plugin library from `StructuredDataDarwinLog.cpp` and links it to the LLDB libraries needed for breakpoint, core, host, interpreter, and target interactions. Finally, explicit dependencies ensure the generated `.inc` files exist before the plugin target compiles.

## Dependencies

- `StructuredDataDarwinLogProperties.td` must be present for all TableGen rules.
- `StructuredDataDarwinLog.cpp` is the plugin implementation source.
- LLDB CMake macros `lldb_tablegen` and `add_lldb_library` must be available.
- The linked LLDB component libraries must be built or available in the same configuration.

## Integration points

- The parent `StructuredData/CMakeLists.txt` adds this subdirectory under the `StructuredData` plugin kind.
- Generated property files are consumed by the DarwinLog plugin source or associated settings code.
- The plugin target integrates with LLDB's plugin loading and structured-data infrastructure through `add_lldb_library(... PLUGIN ...)`.

## Risks

- Missing `add_dependencies()` would allow parallel builds to compile the plugin before generated property headers exist.
- Changes to the `.td` property schema must keep all three generated outputs consistent.
- Link library omissions can produce unresolved symbols only at link time, especially for target or interpreter interactions.
- Because this file only declares build rules, source-level DarwinLog behavior cannot be inferred beyond the linked subsystem dependencies.

## Test/build signals

- CMake generation should produce the `.inc` and `.json` TableGen targets.
- A successful plugin build should create `lldbPluginStructuredDataDarwinLog`.
- Parallel builds are a useful signal for dependency correctness because they expose missing generated-file ordering.
- Installation or plugin enumeration tests should see the DarwinLog structured-data plugin when this target is enabled.
