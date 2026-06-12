# Research: sources/llvm-project/lldb/source/Plugins/Platform/AIX/PlatformAIX.h

## Purpose
This header declares `PlatformAIX`, LLDB's POSIX-derived platform abstraction for local and remote AIX targets.

## Important APIs/data structures
`PlatformAIX` derives from `PlatformPOSIX`. It declares plugin lifecycle functions, `CreateInstance`, plugin naming/description helpers, `GetStatus`, `GetSupportedArchitectures`, trap handler hooks, `GetMmapArgumentList`, and `GetSiginfoType`. It stores `m_supported_architectures` and a private `std::unique_ptr<TypeSystemClang> m_type_system_up`, intended for type construction such as siginfo support.

## Control flow
Users do not construct the plugin directly through this header's API surface except via the constructor and plugin factory. Runtime dispatch flows through `Platform` virtual methods: plugin selection calls `CreateInstance`, status requests call `GetStatus`, memory allocation setup calls `GetMmapArgumentList`, and signal/type queries call trap and siginfo overrides.

## Dependencies
The header depends on `Plugins/Platform/POSIX/PlatformPOSIX.h` and `Plugins/TypeSystem/Clang/TypeSystemClang.h`. Those dependencies establish both the platform behavior inherited from POSIX and the Clang type system used for platform-specific type modeling.

## Integration points
The class lives in `lldb_private::platform_aix`, matching the implementation namespace. It integrates with LLDB's plugin interface through `GetPluginName`, `GetDescription`, `Initialize`, `Terminate`, and `CreateInstance`. It also integrates with remote platform delegation through the inherited `m_remote_platform_sp` used by the implementation.

## Risks
The header exposes `m_supported_architectures` as public state, making accidental external mutation possible inside the codebase. `m_type_system_up` is declared but the implementation currently returns an empty `CompilerType` for siginfo, so the field is unused in this subset. Trap handler hooks are present but currently no-op in the implementation.

## Test/build signals
Compilation verifies the POSIX and Clang type-system dependencies. Behavioral tests should confirm the plugin name is `remote-AIX` for remote instances, host-platform naming is used for host instances, and the declared virtual overrides match the implementation.
