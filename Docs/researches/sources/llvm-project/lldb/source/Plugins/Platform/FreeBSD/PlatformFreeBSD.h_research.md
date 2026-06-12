# Research: sources/llvm-project/lldb/source/Plugins/Platform/FreeBSD/PlatformFreeBSD.h

## Purpose
This header declares LLDB's FreeBSD platform plugin class.

## Important APIs/data structures
`PlatformFreeBSD` derives from `PlatformPOSIX`. It declares lifecycle functions, plugin factory and metadata helpers, `GetStatus`, `GetSupportedArchitectures`, `CanDebugProcess`, `CalculateTrapHandlerSymbolNames`, `GetMmapArgumentList`, and `GetSiginfoType`. State includes public `m_supported_architectures`, private `m_mutex`, and private shared `TypeSystemClang` pointer `m_type_system`.

## Control flow
The plugin is selected through `CreateInstance`, registered by `Initialize`, and deregistered by `Terminate`. Runtime calls dispatch through `Platform` virtual methods to FreeBSD-specific status, debug capability, architecture, mmap, trap, and signal type behavior.

## Dependencies
The header depends on `PlatformPOSIX` and `TypeSystemClang`. It also uses standard synchronization through `std::mutex` and LLDB core types inherited or referenced by virtual method signatures.

## Integration points
The class lives under `lldb_private::platform_freebsd` and is built by the FreeBSD plugin target. It integrates with LLDB's type system for `siginfo_t`, the plugin manager for `remote-freebsd`, and inherited remote platform delegation through `PlatformPOSIX`.

## Risks
`m_supported_architectures` is public, allowing broad mutation. The shared `TypeSystemClang` is protected by a mutex at initialization, but all later type usage depends on the lifetime and correctness of that shared AST. ABI-specific methods must match the implementation's remote FreeBSD assumptions.

## Test/build signals
Build checks should ensure all declared overrides match base signatures. Tests should instantiate host and remote forms and verify plugin name, description, supported architectures, and siginfo type creation.
