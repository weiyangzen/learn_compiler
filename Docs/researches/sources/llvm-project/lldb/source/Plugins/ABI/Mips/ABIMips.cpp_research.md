# Research: sources/llvm-project/lldb/source/Plugins/ABI/Mips/ABIMips.cpp

## Purpose
Provides the Mips ABI plugin aggregator lifecycle for LLDB. It initializes and terminates the concrete SysV Mips and SysV Mips64 ABI plugins.

## Important APIs/data structures
The file defines `LLDB_PLUGIN_DEFINE(ABIMips)` and implements `ABIMips::Initialize` and `ABIMips::Terminate`. It includes `ABISysV_mips.h`, `ABISysV_mips64.h`, and `PluginManager`.

## Control flow
`Initialize` registers both concrete variants by calling `ABISysV_mips::Initialize()` and `ABISysV_mips64::Initialize()`. `Terminate` calls each concrete variant's terminate hook.

## Dependencies
This file depends on the two concrete Mips ABI headers and LLDB plugin macro support. It does not inspect triples or registers directly.

## Integration points
The file is part of the Mips ABI plugin target outside the listed source set's CMake file. It allows LLDB's plugin lifecycle to initialize both 32-bit and 64-bit Mips ABI factories through one aggregator.

## Risks
The concrete Mips implementations are not part of this work item, so this report can only confirm delegation, not variant behavior. Adding a new Mips ABI variant requires updating this aggregator.

## Test/build signals
Build success confirms the concrete Mips headers are available. Runtime plugin checks should show both SysV Mips ABI variants after `ABIMips::Initialize`.
