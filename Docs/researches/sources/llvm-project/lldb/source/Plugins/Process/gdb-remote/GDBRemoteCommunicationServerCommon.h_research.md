# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/GDBRemoteCommunicationServerCommon.h

## Purpose

`GDBRemoteCommunicationServerCommon.h` declares the shared server layer for GDB remote packets that are not specific to one concrete debug backend. It sits between `GDBRemoteCommunicationServer` and derived implementations such as LLGS or platform servers, providing the handler declarations, shared launch/process-list state, packet registration helper, and virtual extension points used by the implementation file.

## Important APIs and Data Structures

- `GDBRemoteCommunicationServerCommon` derives from `GDBRemoteCommunicationServer`.
- `m_process_launch_info` stores launch settings collected by packets such as `A`, `QEnvironment`, `QLaunchArch`, and `QSetSTD*`.
- `m_process_launch_error` records the result of launching for `qLaunchSuccess`.
- `m_proc_infos` and `m_proc_infos_index` store process-list search results for `qfProcessInfo`/`qsProcessInfo`.
- Handler declarations cover launch, host/process/user/group info, speed test, remote file operations, module info, platform shell/mkdir/chmod, qSupported, no-ack mode, stdio setup, and environment setup.
- `RegisterMemberFunctionHandler<T>` adapts derived member functions to the base class `PacketHandler` closure type.
- `LaunchProcess()` is pure virtual and is called after the common layer has parsed launch arguments.
- `FindModuleFile()` and `HandleFeatures()` are virtual hooks that derived servers can override.
- `GetModuleInfo()` is a private helper that combines path resolution, target triple selection, and object-file module-spec matching.

## Control flow

The constructor in the `.cpp` file registers common packet handlers using `RegisterMemberFunctionHandler`. The template helper captures `this` and the member-function pointer, then casts `this` to `T *` before invoking the handler. This allows a derived class to register member functions with the same packet-handler ABI while preserving common code for registration.

Incoming launch-related packets mutate `m_process_launch_info`; when the `A` packet is parsed successfully, the common code calls virtual `LaunchProcess()`. That method is intentionally deferred to derived classes because the common layer does not know whether the process is launched locally, remotely, through a platform service, or through LLGS native process management.

Feature negotiation follows a similar pattern. The common layer parses client features and calls virtual `HandleFeatures`, letting the base common implementation return shared features and derived classes append debug-server-specific features.

## Dependencies

- `GDBRemoteCommunicationServer.h` provides dispatch and response helpers.
- `lldb/Host/ProcessLaunchInfo.h` provides launch state.
- `ProcessInstanceInfoList`, `ProcessInstanceInfo`, `FileSpec`, `ArchSpec`, `ModuleSpec`, and `StreamString` are used in declarations and helper signatures.
- `StringExtractorGDBRemote` is the packet parser passed into every handler.
- LLVM `ArrayRef` and `StringRef` are used by feature and module helpers.

## Integration points

- `GDBRemoteCommunicationServerLLGS` inherits this class and implements `LaunchProcess`, overrides module path lookup, and extends feature negotiation.
- Platform server implementations can inherit the same common handlers while providing different launch and module-resolution behavior.
- Client-side `GDBRemoteCommunicationClient` packet helpers are mirrored by these handler declarations.
- LLDB host services and object-file plugins integrate indirectly through the implementation of the declared handlers.

## Risks

- `RegisterMemberFunctionHandler` uses `static_cast<T *>(this)`. The registered type must match the dynamic object that will handle the packet, or behavior is invalid.
- Shared mutable state such as `m_process_launch_info` and `m_proc_infos` assumes packet sequencing rather than concurrent independent clients.
- Derived `LaunchProcess()` implementations must interpret all fields populated by the common handlers consistently.
- Adding a new common handler requires updating both declaration and constructor registration; forgetting registration makes the packet look unsupported.

## Test/Build Signals

- Build failures in derived servers are likely if handler signatures, `PacketResult`, or the registration helper change.
- Tests should verify that common packet registrations are active for all derived server variants.
- Launch tests need to validate that state collected by common handlers reaches derived `LaunchProcess()` implementations.
- qSupported tests should verify both common features and derived feature additions, because this header defines the virtual feature-extension point.
