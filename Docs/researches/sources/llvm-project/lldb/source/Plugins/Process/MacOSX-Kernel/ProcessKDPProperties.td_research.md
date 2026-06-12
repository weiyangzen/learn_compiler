# Research: sources/llvm-project/lldb/source/Plugins/Process/MacOSX-Kernel/ProcessKDPProperties.td

## Purpose
`ProcessKDPProperties.td` defines the LLDB setting schema for the KDP remote process plugin.

## Important APIs/data structures
The file includes `PropertiesBase.td` and declares one property under `Definition = "processkdp"` and `Path = "plugin.process.kdp-remote"`: `KDPPacketTimeout`, exposed as `packet-timeout`, type `UInt64`, global, default value `5`, with a description indicating seconds.

## Control flow
TableGen consumes this definition to emit property definition, enum, and JSON files. `ProcessKDP.cpp` includes the generated files and reads the timeout through `PluginProperties::GetPacketTimeout`.

## Dependencies
It depends on LLDB TableGen property classes and the CMake rules in this directory.

## Integration points
The generated setting controls the timeout passed into `CommunicationKDP::SetPacketTimeout` during `ProcessKDP` construction.

## Risks
Changing the property name, type, or default affects user-facing settings and generated enum indices. The `.cpp` property accessor assumes the enum generated from this file includes `ePropertyKDPPacketTimeout`.

## Test/build signals
Build signals include successful generation of `ProcessKDPProperties.inc`, enum definitions, and JSON. Runtime signals include `settings show plugin.process.kdp-remote.packet-timeout` reflecting the default and accepting UInt64 values.
