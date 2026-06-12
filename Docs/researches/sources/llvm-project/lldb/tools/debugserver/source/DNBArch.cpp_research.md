# Research: sources/llvm-project/lldb/tools/debugserver/source/DNBArch.cpp

## Purpose

`DNBArch.cpp` implements the static architecture plugin registry behind `DNBArchProtocol`. It tracks the currently selected Mach CPU type/subtype and dispatches architecture queries to the registered plugin for that CPU type.

## Important APIs and Data Structures

- `CPUPluginInfoMap` maps CPU type to `DNBArchPluginInfo`.
- `g_current_cpu_type` and `g_current_cpu_subtype` store the selected architecture.
- `g_arch_plugins` stores registered architecture callbacks.
- `GetArchInfo` returns the selected plugin, if registered.
- Static methods implement plugin registration, architecture selection, register-set lookup, instance creation, and breakpoint-opcode lookup.

## Control Flow

Architecture implementation classes register themselves with `RegisterArchPlugin`. `SetArchitecture` updates the selected CPU type/subtype and returns whether a plugin exists. `GetRegisterCPUType`, `GetRegisterSetInfo`, `Create`, and `GetBreakpointOpcode` call `GetArchInfo` and dispatch to the selected plugin's callbacks; if no plugin is selected, they return `0`, `NULL`, or no register sets.

## Dependencies

The file depends on `DNBArch.h`, Mach CPU types, C++ `std::map`, and `DNBLog` for architecture-selection logging.

## Integration Points

`DNBInitialize` in `DNB.cpp` initializes concrete architecture plugins, and `DNBSetArchitecture` selects one before process/thread operations need register metadata. `MachThread` creation flows call `DNBArchProtocol::Create`.

## Risks

The registry and selected CPU state are global and unsynchronized. Re-registering a CPU type replaces the previous callback entry. If `SetArchitecture` succeeds only by CPU type while subtype carries important behavior, subtype-sensitive logic must live inside the concrete plugin.

## Test and Build Signals

Signals include successful registration of x86_64 or arm64 plugins on matching hosts, `DNBSetArchitecture` returning true for supported strings, false for unsupported CPU types, and register/breakpoint queries returning null only before a valid architecture selection.
