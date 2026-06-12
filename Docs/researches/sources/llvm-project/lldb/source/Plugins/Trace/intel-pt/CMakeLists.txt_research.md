# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/CMakeLists.txt

## Purpose
Configures code generation and optional building for LLDB's Intel Processor Trace plugin. It always generates option/property metadata, but only builds the plugin library when Intel PT support is enabled.

## Important APIs/data structures
- Four `lldb_tablegen` invocations generate command options, property definitions, property enums, and JSON metadata.
- `LLDB_BUILD_INTEL_PT` gates the plugin library build.
- `LIBIPT_INCLUDE_PATH`, `LIBIPT_LIBRARY_PATH`, and `find_library(LIBIPT_LIBRARY ipt ...)` configure libipt.
- `add_lldb_library(lldbPluginTraceIntelPT PLUGIN ...)` defines the plugin with Intel PT source files.

## Control flow
Tablegen targets are declared first. If Intel PT is disabled, CMake returns before requiring libipt. If enabled, it validates the include path, locates the `ipt` library, declares the plugin target, links LLDB libraries plus libipt, and adds dependencies on generated option/property targets.

## Dependencies
Depends on LLVM/LLDB CMake macros, tablegen input files, libipt headers and library, LLVM Support, `lldbCore`, `lldbSymbol`, `lldbTarget`, and `lldbPluginTraceCommon`.

## Integration points
Produces the loadable Intel PT trace plugin and generated command/property includes used by command and settings code. The parent Trace CMake file controls whether this subdirectory is entered and sets plugin kind metadata.

## Risks
Misconfigured libipt paths hard-fail the CMake configure step when Intel PT is enabled. Tablegen files are generated even with the plugin disabled, so generated metadata must not require libipt. Source-list omissions can break plugin features without affecting generated options.

## Test/build signals
Build validation includes successful generation of `TraceIntelPTCommandOptions.inc` and property files. With `LLDB_BUILD_INTEL_PT=ON`, successful linking against libipt and plugin tests for trace start, decoding, bundle load/save, and cursor navigation are key signals.
