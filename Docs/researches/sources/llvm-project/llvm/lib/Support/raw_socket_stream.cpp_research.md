# Research: sources/llvm-project/llvm/lib/Support/raw_socket_stream.cpp

Source group: `group-006393-bcf7dc2a69c6`
Grouped report: `Docs/researches/groups/group-006393-bcf7dc2a69c6_research.md`

## `sources/llvm-project/llvm/lib/Support/raw_socket_stream.cpp`
- Purpose: implements UNIX-domain socket stream support and a listening socket abstraction, with Windows AF_UNIX support where available.
- Important symbols/configuration: Windows `WSABalancer` for `WSAStartup`/`WSACleanup`; address helpers `setSocketAddr`, `getSocketFD`; `ListeningSocket::createUnix/accept/shutdown`; timeout helper `manageTimeout`; `raw_socket_stream::createConnectedUnix/read`.
- Dependencies: sockets/poll APIs (`socket`, `bind`, `listen`, `accept`, `poll` or `WSAPoll`), filesystem existence checks, `Expected`/`Error`, raw fd streams, AF_UNIX headers, `_open_osfhandle` on Windows.
- Integration role: lets LLVM components communicate over local sockets using the existing `raw_fd_stream`/`raw_ostream` model, including timed accept/read operations.
- Risks: shutdown/cancellation is concurrency-sensitive and handled with an atomic FD plus a pipe wakeup; poll semantics differ across platforms; AF_UNIX on Windows is niche and depends on Winsock support; Cygwin requires special `SO_PEERCRED` suppression to avoid deadlock in the described handshake case.
- Study notes: `createUnix` carefully distinguishes stale socket-path files from genuinely bound sockets; timeout logic converts interrupts into retries and maps cancellation/timeouts to `std::errc`; accepted/connected sockets are exposed as `raw_socket_stream`, reusing file-descriptor stream logic.
