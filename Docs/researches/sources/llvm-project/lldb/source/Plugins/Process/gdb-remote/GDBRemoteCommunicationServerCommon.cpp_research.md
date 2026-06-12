# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/GDBRemoteCommunicationServerCommon.cpp

## Purpose

`GDBRemoteCommunicationServerCommon.cpp` implements packet handlers shared by LLDB's GDB remote servers. It covers host metadata, process lookup, user/group names, launch setup, remote file operations, shell/directory/permission helpers, module information lookup, qSupported feature negotiation, and common process-info response formatting. It is the reusable layer below concrete servers such as LLGS and platform servers.

## Important APIs and Data Structures

- The constructor registers handlers for common packets including `A`, `QEnvironment`, `QLaunchArch`, `qHostInfo`, `qfProcessInfo`, `qsProcessInfo`, `qUserName`, `qGroupName`, `qSpeedTest`, `vFile:*`, `qPlatform_*`, `qModuleInfo`, `jModulesInfo`, `QStartNoAckMode`, `QSetSTD*`, and `qSupported`.
- `m_process_launch_info` accumulates launch arguments, environment, working directory, architecture, file actions, and flags before the virtual `LaunchProcess()` call.
- `m_process_launch_error` stores launch status for `qLaunchSuccess`.
- `m_proc_infos` and `m_proc_infos_index` implement paged process-list replies for `qfProcessInfo` and `qsProcessInfo`.
- `CreateProcessInfoResponse` and `CreateProcessInfoResponse_DebugServerStyle` serialize process metadata into gdb-remote key/value responses.
- `FindModuleFile`, `GetModuleInfo`, `Handle_qModuleInfo`, and `Handle_jModulesInfo` provide binary/module lookup and UUID/triple/offset/size reporting.
- `HandleFeatures` advertises common server features such as packet size, no-ack mode, qEcho, and native signals.

## Control flow

At construction, every common packet type is registered with `RegisterMemberFunctionHandler`. The helper from the header binds packet type to a member function on the final derived object, allowing virtual overrides such as `LaunchProcess`, `FindModuleFile`, and `HandleFeatures` to participate.

Host and process discovery handlers parse name/value packet payloads with `StringExtractorGDBRemote`, query LLDB host services, and serialize results with `StreamString` or `StreamGDBRemote`. `qHostInfo` collects architecture, pointer size, distribution id, Apple-specific Mach-O/OS fields, endian, OS version/build/kernel, hostname, watchpoint exception timing, and optional default packet timeout. `qfProcessInfo` builds a `ProcessInstanceInfoMatch`, calls `Host::FindProcesses`, stores all matches, and delegates first-page output to `qsProcessInfo`.

Launch setup is stateful. `QEnvironment`, `QEnvironmentHexEncoded`, `QLaunchArch`, `QSetSTDIN`, `QSetSTDOUT`, `QSetSTDERR`, and `QSetDetachOnError` mutate `m_process_launch_info`. The `A` packet decodes indexed hex arguments, sets executable file from argument zero, appends arguments, calls virtual `LaunchProcess()`, and stores the result for `qLaunchSuccess`.

File operations implement the `vFile` family using LLDB `FileSystem`, `NativeFile`, and LLVM filesystem APIs. Open returns a raw descriptor without closing it; close wraps the descriptor in `NativeFile` with ownership; read/write use offset operations and escaped binary data; fstat serializes `GDBRemoteFStatData`; stat is explicitly unimplemented.

Module info flow resolves a requested module path and target triple, obtains object-file module specifications, finds a matching `ModuleSpec`, then replies with UUID or MD5, triple, file path, file offset, and file size. JSON module info repeats that lookup for an array of queries and emits escaped JSON.

## Dependencies

- Base server functionality comes from `GDBRemoteCommunicationServerCommon.h` and `GDBRemoteCommunicationServer`.
- Host/platform dependencies include `Host`, `HostInfo`, `FileSystem`, `File`, `NativeFile`, `FileAction`, `ProcessLaunchInfo`, `ProcessInstanceInfo`, and `Platform`.
- Object and module lookup depends on `ModuleSpec`, `ModuleSpecList`, `ObjectFile::GetModuleSpecifications`, `ArchSpec`, and `llvm::Triple`.
- Packet parsing and formatting depend on `StringExtractorGDBRemote`, `StreamString`, `StreamGDBRemote`, `StructuredData`, and LLVM JSON.
- Android-specific module lookup depends on `HostInfoAndroid` and `ZipFileResolver` when built for Android.

## Integration points

- Derived servers provide `LaunchProcess()` to turn the accumulated launch information into a concrete inferior.
- Derived servers may override `FindModuleFile()` to resolve module paths from a live process before falling back to host resolution.
- Derived servers extend qSupported by overriding `HandleFeatures()` and appending feature strings.
- Client-side methods in `GDBRemoteCommunicationClient` correspond directly to these handlers: remote file APIs, process lookup, host info, environment/stdio/launch setup, module info, qEcho, no-ack mode, and qLaunchSuccess.
- LLDB object-file plugins are part of module-info replies because `ObjectFile::GetModuleSpecifications` determines UUID and slice metadata.

## Risks

- Packet parsing is strict and often returns numeric protocol errors. Small changes to packet grammar can break compatibility with existing clients.
- `Handle_vFile_Open` intentionally leaks descriptor ownership to the remote protocol. Close semantics depend on the client later sending `vFile:close`.
- `Handle_vFile_pRead` currently reports the requested count on success, not a separately updated byte count. Any change to `NativeFile::Read` semantics should be checked carefully.
- Several operations expose host filesystem and shell behavior through the remote protocol. Correct path decoding, permission handling, and error mapping are important for security and diagnostics.
- `Handle_qPlatform_shell` uses a fixed ten-second timeout and currently ignores packet-specified timeout support.
- `Handle_vFile_Stat` is unimplemented, so clients must handle the empty unimplemented response.
- Module lookup behavior differs on Android zip-backed shared libraries and on LLGS overrides that consult loaded module file specs.

## Test/Build Signals

- Packet tests should cover `qHostInfo`, process-list pagination, user/group name lookup, qSupported response strings, qEcho, launch argument parsing, environment setup, stdio file actions, and qLaunchSuccess failure strings.
- File protocol tests should exercise open/read/write/close, size, mode, exists, symlink, unlink, fstat, MD5, mkdir, chmod, and error mapping to GDB errno values.
- Module tests should cover plain files, UUID-present binaries, MD5 fallback, nonmatching triples, missing files, JSON batch requests, and Android zip library paths when applicable.
- Build signals include changes in Host/FileSystem APIs, `GDBRemoteFStatData` layout, `ObjectFile` module specification APIs, and `StringExtractorGDBRemote` packet enum names.
