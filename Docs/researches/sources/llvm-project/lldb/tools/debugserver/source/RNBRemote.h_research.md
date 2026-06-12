# Research: sources/llvm-project/lldb/tools/debugserver/source/RNBRemote.h

## Purpose

`RNBRemote.h` declares the central gdb-remote protocol endpoint used by LLDB's Darwin `debugserver`. The `RNBRemote` class owns the remote socket, process context, packet queue, packet dispatch table, register/thread selection state, compression state, and the public packet handlers that implement debugserver's remote protocol surface.

The header is intentionally broad: it exposes all packet handler entry points implemented in `RNBRemote.cpp`, while keeping packet parsing, transport receive queues, breakpoint execution helpers, and dispatch queue metadata in protected or private class internals.

## Important APIs and Data Structures

- `enum event_loop_mode`: Defines high-level loop modes: `debug_nub`, `gdb_remote_protocol`, and `done`.
- `enum class compression_types`: Enumerates supported send-side compression modes: `zlib_deflate`, `lz4`, `lzma`, `lzfse`, and `none`.
- `RNBRemote::PacketEnum`: Large packet identity enum covering acknowledgements, control packets, memory/register packets, breakpoint/watchpoint packets, `q`/`Q` feature and configuration packets, JSON packets, compression, profiling, transfer, and newer multi-memory/multi-breakpoint requests.
- `HandlePacketCallback`: Pointer-to-member callback type for packet dispatch.
- Public lifecycle and protocol APIs:
  - `Initialize()` initializes the debug nub layer.
  - `InitializeRegisters(bool force = false)` builds or refreshes dynamic register metadata.
  - `HandleAsyncPacket()` handles packets valid while the inferior is running.
  - `HandleReceivedPacket()` handles normal stopped-state packets.
  - `StartReadRemoteDataThread()` / `StopReadRemoteDataThread()` manage the socket reader thread.
  - `NotifyThatProcessStopped()` sends a stop reply for the current process state.
- Thread selection APIs:
  - `GetContinueThread()` / `SetContinueThread()` manage the thread used by continue/step operations.
  - `GetCurrentThread()` / `SetCurrentThread()` manage the default thread for register and other thread-specific operations.
- Packet handler methods: The header declares a method for each recognized packet family, including memory (`m`, `M`, `x`, `X`, `MultiMemRead`), registers (`p`, `P`, save/restore), process control (`c`, `C`, `s`, `S`, `D`, `k`, `vAttach`, `vCont`), breakpoints (`z`/`Z`, `jMultiBreakpoint`), launch setup (`A`, `QEnvironment`, stdio, cwd, arch, ASLR), feature queries (`qSupported`, `qHostInfo`, `qProcessInfo`, `qXfer`), JSON queries, profiling, compression, and memory tagging.
- `BreakpointResult`: Private result type used by shared breakpoint/watchpoint execution logic. It distinguishes success, error-with-code, ill-formed input, and unimplemented request kinds.
- `Packet`: Protected dispatch table row with packet enum, stopped-state callback, running-state callback, packet abbreviation, printable name, and `IsPlatformPacket()` classification.
- `DispatchQueueOffsets`: Stores offsets into libdispatch queue structures and exposes `GetThreadQueueInfo()` to decode dispatch queue name, width, serial number, and queue object from inferior memory.
- Main member state:
  - `RNBContext m_ctx` and `RNBSocket m_comm` are the major integration objects.
  - `m_packets`, `m_rx_packets`, and `m_rx_partial_data` implement dispatch metadata and receive buffering.
  - `m_mutex`, `m_rx_pthread`, and event bits in `RNBContext` coordinate the socket read thread.
  - `m_continue_thread`, `m_thread`, `m_thread_suffix_supported`, and `m_list_threads_in_stop_reply` affect packet semantics.
  - `m_max_payload_size`, `m_noack_mode`, `m_enable_error_strings`, and compression fields affect wire encoding.
  - `m_dispatch_queue_offsets_addr`, `m_dispatch_queue_offsets`, and `m_qSymbol_index` support symbol-mediated dispatch queue metadata discovery.

## Control Flow

At construction time the implementation calls `CreatePacketTable()` to populate `m_packets` with packet abbreviations and callbacks. Incoming data is received by a background reader thread, segmented into complete packets, and queued in `m_rx_packets`. Main-loop protocol code then calls either `HandleReceivedPacket()` or `HandleAsyncPacket()`, which resolves a payload to a `Packet` table entry and invokes the relevant callback.

The header separates normal and async dispatch by giving each `Packet` two callback slots. Most packets have only a normal callback; the halt packet (`^C`) has an async callback for interrupting a running inferior.

Thread-oriented control flow is centralized by `GetCurrentThread()`, `SetCurrentThread()`, and `ExtractThreadIDFromThreadSuffix()`. If thread suffix support has not been negotiated, register packets use the current thread in `m_thread` or query the DNB layer for the process current thread.

Breakpoint control flow is abstracted through `ExecuteBreakpointRequest()`, allowing both single `z`/`Z` packets and JSON multi-breakpoint packets to share parsing and DNB breakpoint/watchpoint calls.

## Dependencies

The header directly depends on debugserver-local interfaces:

- `DNB.h` for process, thread, register, breakpoint, watchpoint, and memory types.
- `RNBContext.h` for target context, launch state, event bits, ignored exceptions, stdio/cwd/environment state, and process ID storage.
- `RNBDefs.h` for RNB error types and shared remote definitions.
- `RNBSocket.h` for packet transport.

It also depends on C++ standard containers and strings: `deque`, `map`, `string`, and `vector`. The method declarations require `pthread_t` and `std::mutex` through included transitive headers or platform headers in the implementation; the class stores both directly.

## Integration Points

- `RNBContext`: Process identity, launch configuration, event synchronization, detach-on-error policy, ignored exceptions, and process events all flow through this object.
- `RNBSocket`: All gdb-remote wire I/O is mediated by `m_comm`.
- DNB/debug nub APIs: Almost every handler declared here eventually delegates target operations to DNB functions.
- JSON support: Several handlers return JSON via `JSONGenerator::Dictionary` or `JSONGenerator::ObjectSP`.
- LLDB remote protocol: Packet enum names and handler declarations form the contract with LLDB's remote client.
- Darwin dispatch queues and dyld: The dispatch queue offsets and symbol lookup members exist to enrich thread and stop replies with Darwin-specific metadata.

## Risks

- The packet enum, handler declarations, and `CreatePacketTable()` implementation must stay synchronized. Adding a packet requires changes in multiple places.
- Packet matching is prefix-based, so ordering matters. The implementation specifically requires `MultiMemRead` before `M`; the header does not enforce that invariant.
- The class has substantial mutable state shared between the read thread and main protocol handling. `m_rx_packets` and `m_rx_partial_data` are mutex-protected, but other protocol state depends on higher-level event-loop discipline.
- Global register-map state is not visible in the header but is driven by `InitializeRegisters()`, so callers must ensure register discovery occurs after a valid process/architecture is available.
- Compression and no-ack mode alter packet framing behavior; incorrect negotiation can desynchronize the client and server.
- `DispatchQueueOffsets` represents inferior memory layout. If the symbol value or layout version is wrong, queue metadata can be missing or misleading.

## Test and Build Signals

- Build signals include compile coverage for declaration/definition parity between this header and `RNBRemote.cpp`, especially every `HandlePacket_*` declaration.
- Protocol tests should exercise packet dispatch table registration, unknown packet fallback, thread suffix negotiation, no-ack negotiation, compression negotiation, and the `z`/`Z` plus `jMultiBreakpoint` shared breakpoint path.
- Integration tests need a Darwin debugserver environment because most declared operations depend on Mach, DNB, libdispatch, dyld, process attach, and platform security behavior.
- Focused packet-level tests can mock `RNBSocket` and DNB functions to verify `HandleReceivedPacket()` and `HandleAsyncPacket()` route to the expected callbacks without requiring a live inferior.
