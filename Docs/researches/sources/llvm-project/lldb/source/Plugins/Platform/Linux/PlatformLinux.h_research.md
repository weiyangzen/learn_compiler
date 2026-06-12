# Research: sources/llvm-project/lldb/source/Plugins/Platform/Linux/PlatformLinux.h

## Purpose
This header declares LLDB's Linux platform plugin and the Linux-specific overrides layered on POSIX platform behavior.

## Important APIs/data structures
`PlatformLinux` derives from `PlatformPOSIX`. It declares lifecycle functions, `CreateInstance`, plugin metadata helpers, `GetStatus`, `GetSupportedArchitectures`, `GetResumeCountForLaunchInfo`, `CanDebugProcess`, trap handler APIs, `GetMmapArgumentList`, `GetSiginfoType`, and `GetStopInfoFromSiginfo`. State includes public `m_supported_architectures`, private `m_mutex`, and shared `m_type_system`.

## Control flow
Creation and lifecycle are controlled by the plugin manager. Runtime platform operations dispatch through the declared virtual overrides, with the implementation selecting local/remote architecture lists, signal behavior, and launch handling.

## Dependencies
The header depends on `PlatformPOSIX` and `TypeSystemClang`. It also uses LLDB types for launches, unwind plans, compiler types, stop info, and threads through base headers and declarations.

## Integration points
Android includes this header and derives from `PlatformLinux`. LLDB's process and thread subsystems use `GetStopInfoFromSiginfo`, `GetSiginfoType`, and trap unwind methods to interpret Linux signal stops. The plugin manager exposes the class as `remote-linux`.

## Risks
The public architecture vector can be mutated outside the class. The cached type system must match the triple used to build siginfo types, so mixed-triple use would be risky if one plugin instance services multiple incompatible targets. Derived classes such as Android inherit Linux defaults unless explicitly overridden.

## Test/build signals
Build validation comes from Linux and Android plugin compilation. Tests should verify declared override behavior remains compatible with `PlatformPOSIX` and that Android overrides do not accidentally bypass required Linux base behavior.
