# Research: sources/llvm-project/lldb/source/Plugins/ABI/PowerPC/ABIPowerPC.cpp

## Purpose
Provides the top-level PowerPC ABI plugin coordinator. This file does not implement calling-convention behavior directly; it initializes and terminates the 32-bit and 64-bit PowerPC SysV ABI plugins.

## Important APIs/data structures
- `LLDB_PLUGIN_DEFINE(ABIPowerPC)` declares the plugin definition for the PowerPC ABI group.
- `ABIPowerPC::Initialize` calls `ABISysV_ppc::Initialize()` and `ABISysV_ppc64::Initialize()`.
- `ABIPowerPC::Terminate` calls the matching termination functions for both SysV classes.

## Control flow
LLDB plugin loading enters `ABIPowerPC::Initialize`, which delegates registration to the concrete 32-bit and 64-bit ABI classes. Unloading follows the reverse coordinator path through `ABIPowerPC::Terminate`, which unregisters those concrete plugins.

## Dependencies
Includes `ABIPowerPC.h`, `ABISysV_ppc.h`, `ABISysV_ppc64.h`, and `lldb/Core/PluginManager.h`. The direct dependency on `PluginManager` is present for plugin definition/registration conventions even though the concrete calls are delegated.

## Integration points
This file links the architecture family plugin to the two concrete implementations. It is included in `lldbPluginABIPowerPC` by the local CMake file and is the family-level entry point that ensures both `sysv-ppc` and `sysv-ppc64` become available.

## Risks
The coordinator assumes both concrete ABI implementations are always linked into the same plugin. If one implementation is removed from the build without updating this file, compilation or link failures will result. Initialization ordering is simple, but any future shared state would need explicit ordering or rollback handling.

## Test/build signals
Build signals are successful compilation and linkage of `lldbPluginABIPowerPC`. Runtime signals are plugin initialization registering both 32-bit and 64-bit PowerPC ABI names, and termination unregistering both without stale plugin entries.
