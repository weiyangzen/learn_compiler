# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/Darwin-Kernel/DynamicLoaderDarwinKernelProperties.td

## Purpose
This TableGen file defines debugger properties for the `plugin.dynamic-loader.darwin-kernel` settings namespace. These settings control automatic kext loading and the aggressiveness of Darwin kernel discovery during attach.

## Important APIs/data structures
The file includes `PropertiesBase.td` and declares a property definition named `dynamicloaderdarwinkernel` at path `plugin.dynamic-loader.darwin-kernel`.

It defines `LoadKexts`, a global boolean property with default `true`, described as automatic loading of kext images when attaching to a kernel. It also defines `ScanType`, a global enum property with default `eKASLRScanNearPC`, using `OptionEnumValues(g_kaslr_kernel_scan_enum_values)`.

## Control flow
There is no executable control flow in this file. At build time, TableGen consumes the property declarations and generates C++ property plumbing used by the Darwin kernel dynamic-loader plugin and debugger initialization.

## Dependencies
The file depends on LLDB's TableGen property framework and on an enum value provider named `g_kaslr_kernel_scan_enum_values`, which is referenced rather than defined here.

## Integration points
The properties integrate with debugger settings under `plugin.dynamic-loader.darwin-kernel`. `LoadKexts` influences whether kext images are automatically materialized on attach, while `ScanType` controls how many process-memory reads the Darwin kernel search path is allowed to perform.

## Risks
Because `LoadKexts` defaults to true, kernel sessions may incur startup cost from kext module loading. `ScanType` is a tradeoff between attach latency and discovery robustness; too narrow a scan can miss kernels in unusual layouts, while broader scans can issue many memory reads. The enum reference must stay synchronized with the C++ option table.

## Test/build signals
Build signals are successful TableGen generation and compilation of property accessors. Runtime signals are visible debugger settings at `settings show plugin.dynamic-loader.darwin-kernel.load-kexts` and `settings show plugin.dynamic-loader.darwin-kernel.scan-type`, plus behavior changes in kernel attach when those settings are toggled.
