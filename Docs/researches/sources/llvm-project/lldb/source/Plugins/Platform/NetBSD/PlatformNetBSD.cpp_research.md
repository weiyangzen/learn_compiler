# Research: sources/llvm-project/lldb/source/Plugins/Platform/NetBSD/PlatformNetBSD.cpp

## Purpose
Implements LLDB's NetBSD platform plugin for local NetBSD hosts and remote NetBSD targets.

## Important APIs/data structures
Defines lifecycle registration, `CreateInstance`, `GetStatus`, supported architectures, `GetResumeCountForLaunchInfo`, `CanDebugProcess`, trap handlers, mmap argument conversion, and `GetSiginfoType`. It maintains `m_supported_architectures`, a mutex, and cached `TypeSystemClang` for synthetic `siginfo_t`.

## Control flow
The factory creates remote NetBSD platforms for forced creation or NetBSD OS triples. Initialization installs a host platform on `__NetBSD__` and registers `remote-netbsd`. Constructor picks host architectures locally or x86_64/x86 NetBSD remote architectures. Launch resume counting accounts for debug stops, shell execs, and shells that re-exec themselves. `GetSiginfoType` builds a Clang AST record/union layout matching NetBSD signal info.

## Dependencies
Depends on `PlatformPOSIX`, LLDB plugin manager, `HostInfo`, optional POSIX `uname`, `TypeSystemClang`, and NetBSD mmap flag constants defined locally for remote targeting.

## Integration points
Uses inherited POSIX remote connection, file transfer, attach, and dynamic library loading behavior. Exposes platform-specific mmap arguments and siginfo type to process/debugging code.

## Risks
Synthetic siginfo layout must track NetBSD ABI changes. Resume-count heuristics depend on shell behavior. Remote architecture list is limited to x86_64/x86.

## Test/build signals
Validate plugin selection for NetBSD triples, host status output on NetBSD, shell resume counts, mmap flag conversion, `CanDebugProcess`, and siginfo layout for 32-bit and 64-bit triples.
