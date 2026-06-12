# Research: sources/linux/tools/testing/selftests/net/tcp_mmap.c

## Purpose
This reference selftest and benchmark exercises TCP receive zero-copy through `TCP_ZEROCOPY_RECEIVE` and `mmap()` while also supporting ordinary read mode, sender `MSG_ZEROCOPY`, receive low-water hints, pacing, MSS tuning, hashing, and optional SHA256 integrity verification.

## Important APIs/Data Structures
- `FILE_SZ` is the fixed 32 GiB transfer target.
- Global flags `zflg`, `xflg`, `keepflag`, and `integrity` control zero-copy, XOR hashing, retained mappings, and SHA256 verification.
- `mmap_large_buffer()` allocates the userspace buffer, first trying huge pages.
- `struct tcp_zerocopy_receive zc` is passed to `getsockopt(TCP_ZEROCOPY_RECEIVE)`.
- `child_thread()` handles one accepted receiver connection and reports throughput.
- `do_accept()` accepts connections and starts detached receiver threads.
- `setup_sockaddr()`, `apply_rcvsnd_buf()`, `default_huge_page_size()`, and `randomize()` support configuration and data generation.

## Control Flow
In server mode (`-s`), `main()` creates a listener, applies socket options, binds, listens, and loops forever in `do_accept()`. Each accepted socket is processed by `child_thread()`, which optionally maps the socket for zero-copy receive, polls for input, repeatedly calls `TCP_ZEROCOPY_RECEIVE`, reads skipped bytes when needed, updates hash or digest state, and prints throughput and CPU usage when complete.

In client mode, `main()` connects to the target host, optionally enables `SO_ZEROCOPY`, allocates a large buffer, optionally randomizes and digests it, sends `FILE_SZ` bytes using either `send(..., MSG_ZEROCOPY)` or normal send, and sends the SHA256 digest when integrity mode is enabled.

## Dependencies
The file depends on Linux TCP headers for `TCP_ZEROCOPY_RECEIVE`, OpenSSL EVP/SHA256 APIs, pthreads, mmap, huge pages if available, `SO_ZEROCOPY`, `SO_RCVLOWAT`, `SO_MAX_PACING_RATE`, and IPv4/IPv6 socket APIs. Receiver zero-copy requires NIC or loopback/MSS conditions that produce page-aligned TCP payloads.

## Integration Points
This is a standalone net selftest utility and performance reference. It is often run as a server/client pair by humans or scripts to compare ordinary receive and TCP mmap receive behavior.

## Risks
The transfer is large by default, so runtime can be long. Zero-copy receive effectiveness depends on MTU/MSS alignment and kernel support; otherwise the test falls back to reads for skipped data or disables `zflg` after mmap failure. `keepflag` is parsed but not used in the shown code path. The helper `randomize()` reopens `/dev/urandom` each call and stores the fd in a static that is not reused.

## Test/Build Signals
Build requires OpenSSL development headers/libraries and Linux TCP UAPI definitions. Runtime success is measured by zero exit status, receiver throughput output, optional `SHA256 is correct`, and a high mmap percentage when zero-copy conditions are satisfied.
