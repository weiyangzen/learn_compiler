# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sockmap_ktls.c

## Purpose
This test validates interactions between sockmap/sockhash and kernel TLS sockets. It checks that sockets with TLS ULP cannot be inserted incorrectly, that kTLS TX/RX works with sockmap programs, and that regressions around cork, push, pop, buffer exhaustion, and TLS RX verdict ordering are covered.

## Important APIs/data structures
Important helpers include `init_ktls_pairs()`, `create_ktls_pairs()`, `test_sockmap_ktls_update_fails_when_sock_has_ulp()`, and kTLS data-path tests. TLS setup uses `struct tls12_crypto_info_aes_gcm_128`, `TCP_ULP`, `SOL_TLS`, `TLS_TX`, and `TLS_RX`. BPF programs and maps come from `test_sockmap_ktls.skel.h`, while socket-pair helpers come from `sockmap_helpers.h`.

## Control flow
`test_sockmap_ktls()` runs update-failure tests for IPv4/IPv6 and sockmap/sockhash, then runs kTLS data-path tests for IPv4 and IPv6 stream sockets. The data-path tests create TCP pairs, attach sk_msg or sk_skb verdict programs, insert sockets into sockmap, configure TLS, send data, and validate receives. Specific cases test simple offload, corking until enough bytes arrive, optional pushed bytes, low-buffer send loops, BPF pop/trim policies, and a reverse-order UAF regression where receiver insertion into sockmap precedes TLS RX setup.

## Dependencies
Dependencies include kTLS support, AES-GCM-128 TLS 1.2 UAPI, sockmap/sockhash, BPF sk_msg and sk_skb verdict programs, `SO_RCVBUFFORCE`/`SO_SNDBUFFORCE` privileges for the no-buffer case, and IPv4/IPv6 TCP loopback sockets.

## Integration points
The file integrates TLS ULP setup with sockmap map updates and BPF verdict programs. It specifically verifies that sockmap does not corrupt saved socket protocol operations and that TLS RX ownership of receive queues is preserved when sockmap verdict callbacks are installed.

## Risks
kTLS feature availability and privileges can vary across kernels. The helper `fmt_test_name()` appears to use constant expressions rather than comparing its parameters, so generated names may not reflect the actual family/map type even though test behavior does. Data-path tests are sensitive to TLS record behavior, buffer sizing, and receive timeouts.

## Test/build signals
Passing requires sockmap/sockhash update failure for sockets already using TLS ULP, successful TLS send/receive data integrity, expected cork/push/pop lengths and byte contents, no-buffer send loop survival, and successful TLS RX verdict regression case without WARN/UAF symptoms.
