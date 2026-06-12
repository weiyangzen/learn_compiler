# Research: sources/llvm-project/lldb/source/Plugins/Process/MacOSX-Kernel/CommunicationKDP.h

## Purpose
`CommunicationKDP.h` declares LLDB's communication layer for the KDP remote protocol. It defines the protocol command vocabulary, packet constants, request APIs, and cached connection state needed by the kernel process plugin.

## Important APIs/data structures
Important declarations include `CommunicationKDP : Communication`, `kMaxPacketSize`, `kMaxDataSize`, `PacketStreamType`, `CommandType`, `KDPError`, and `PacketType`. Member state tracks address size, byte order, buffered bytes, packet timeout, sequence lock, running predicate, session key, request/exception sequence IDs, KDP version, host CPU info, and kernel version text.

## Control flow
The header separates public request APIs from protected packet primitives. Callers use public methods for connect, reattach, disconnect, memory/register IO, raw requests, metadata access, resume/suspend, and breakpoints. Implementations use protected helpers to construct headers, send with locking, wait for packets, parse cached bytes, dump packets, and lazily populate cached settings.

## Dependencies
It depends on `lldb/Core/Communication.h`, `Listener`, `Predicate`, `StreamBuffer`, LLDB private types, STL string/list/mutex, and consumers that understand KDP command semantics.

## Integration points
`ProcessKDP` uses this class as its transport adapter. KDP register contexts depend on the register read/write APIs, and the process plugin command object exposes `SendRawRequest` for manual packet testing.

## Risks
The class exposes raw protocol commands with minimal type safety. Recursive mutex use simplifies nested packet handling but can hide ordering mistakes. Cached metadata can become stale across reattach or reconnect unless `ClearKDPSettings` is called.

## Test/build signals
Build coverage requires the MacOSX-Kernel plugin and all LLDB utility headers. Tests should validate packet header encoding, timeout setting behavior, command enum values, and public API compatibility with `ProcessKDP`.
