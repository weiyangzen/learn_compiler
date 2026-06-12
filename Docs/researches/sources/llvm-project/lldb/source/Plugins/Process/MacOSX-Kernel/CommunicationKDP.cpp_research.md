# Research: sources/llvm-project/lldb/source/Plugins/Process/MacOSX-Kernel/CommunicationKDP.cpp

## Purpose
`CommunicationKDP.cpp` implements the wire protocol for Apple's Kernel Debugging Protocol. It builds request packets, serializes access to request/reply traffic, parses incoming KDP packets, caches remote metadata, and exposes memory, register, breakpoint, resume, suspend, and raw-packet operations.

## Important APIs/data structures
The implementation centers on `CommunicationKDP`, `PacketStreamType`, `DataExtractor`, the 8-byte KDP packet header, sequence IDs, session key, cached version/feature/hostinfo fields, cached kernel version string, and the `m_is_running` predicate. Public protocol methods include `SendRequestConnect`, `SendRequestReattach`, `SendRequestReadMemory`, `SendRequestWriteMemory`, `SendRequestReadRegisters`, `SendRequestWriteRegisters`, `SendRawRequest`, `SendRequestResume`, `SendRequestSuspend`, and `SendRequestBreakpoint`.

## Control flow
Requests are created by `MakeRequestPacketHeader`, sent under `m_sequence_mutex`, retried up to three times, and matched against replies by sequence ID and command. `CheckForPacket` appends incoming bytes to `m_bytes`, recognizes exception/termination requests and reply packets, ACKs async exception/termination requests, updates running state, and copies complete packets into owned buffers. Metadata accessors lazily send KDP_VERSION, KDP_HOSTINFO, and KDP_KERNELVERSION. Memory and breakpoint methods select 32-bit or 64-bit commands based on KDP version.

## Dependencies
The file depends on LLDB communication primitives, `Connection`, `DataExtractor`, `StreamBuffer`, logging through `ProcessKDPLog`, Mach-O architecture decoding through `ArchSpec`, socket byte-order helpers, and KDP command constants declared in the header.

## Integration points
`ProcessKDP` owns a `CommunicationKDP` instance and uses it for remote connection setup, resume/stop polling, memory IO, register contexts, and KDP-specific command-line packet sending. `ThreadKDP` consumes parsed exception packets indirectly through `ProcessKDP::AsyncThread`.

## Risks
The sequence/retry logic assumes one outstanding request sequence and native-endian packet lengths. Running-state suppression can block packets if state tracking diverges. Packet parsing must discard junk without losing sync. `strtoul` load-address parsing and UUID extraction rely on kernel-version string conventions.

## Test/build signals
Signals include packet dump coverage, request/reply sequence mismatch handling, exception ACK handling, 32/64-bit memory commands, register read/write error propagation, and Darwin plugin build coverage. Integration testing needs a KDP endpoint or protocol-level fake transport.
