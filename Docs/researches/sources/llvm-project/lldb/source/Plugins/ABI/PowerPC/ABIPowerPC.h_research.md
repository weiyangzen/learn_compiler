# Research: sources/llvm-project/lldb/source/Plugins/ABI/PowerPC/ABIPowerPC.h

## Purpose
Declares the minimal family-level PowerPC ABI plugin coordinator. It exists to expose static initialization and termination entry points for the concrete PowerPC ABI implementations.

## Important APIs/data structures
- `class ABIPowerPC` contains only two public static methods: `Initialize` and `Terminate`.
- Header guard `LLDB_SOURCE_PLUGINS_ABI_POWERPC_ABIPOWERPC_H` protects the declaration.

## Control flow
The header defines no runtime logic. Consumers call `ABIPowerPC::Initialize()` to register concrete PowerPC ABI plugins and `ABIPowerPC::Terminate()` to unregister them. The implementation delegates to `ABISysV_ppc` and `ABISysV_ppc64`.

## Dependencies
This header has no includes. It intentionally avoids depending on LLDB or LLVM types because the coordinator API is static and parameterless.

## Integration points
Used by `ABIPowerPC.cpp`, which is part of `lldbPluginABIPowerPC`. The declaration is the stable interface for LLDB plugin initialization code that treats PowerPC as a family plugin rather than directly touching each concrete ABI.

## Risks
The header provides no namespace wrapper in this local form, so symbol naming must remain unique. Because it exposes only static lifecycle methods, any future family-level state would require changing the interface or moving state management into the implementation.

## Test/build signals
Compile checks ensure implementation signatures match this declaration. Runtime validation is indirect: PowerPC ABI plugin initialization should make both concrete SysV plugins available, and plugin termination should remove them cleanly.
