# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformMacOSXProperties.td

## Purpose
Defines TableGen-backed settings for Darwin platform plugins in this directory.

## Important APIs/data structures
The `platformdarwinkernel` definition at `platform.plugin.darwin-kernel` declares `kext-directories` as a `FileSpecList`. The `platformdarwin` definition at `platform.plugin.darwin` declares `ignored-exceptions` as a string containing pipe-separated Mach exception names.

## Control flow
The file is consumed by LLDB TableGen rules to generate property definitions, enum indices, and property metadata included by C++ implementations. Runtime code indexes these generated properties with enum constants.

## Dependencies
Includes `PropertiesBase.td` and depends on LLDB's property TableGen pipeline.

## Integration points
`PlatformDarwinKernel.cpp` includes generated `PlatformMacOSXProperties.inc` and `PlatformMacOSXPropertiesEnum.inc` for kernel search directories. Darwin base code uses the ignored-exceptions setting.

## Risks
Property names and definitions are ABI-like user settings; renames or type changes can break scripts and saved settings. Enum order matters to C++ property-index accessors.

## Test/build signals
Build validation is TableGen generation of property `.inc` files and JSON. Runtime validation is `settings show platform.plugin.darwin-kernel.kext-directories` and `settings show platform.plugin.darwin.ignored-exceptions`.
