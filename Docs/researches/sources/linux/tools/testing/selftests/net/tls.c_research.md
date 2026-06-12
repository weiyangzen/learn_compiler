# Research: sources/linux/tools/testing/selftests/net/tls.c

## Purpose

`tls.c` is a broad kselftest harness for the Linux kernel TLS ULP. It validates TLS socket setup, cipher configuration, send/receive paths, splice/sendfile behavior, control records, polling semantics, key update/rekey flows, error handling, zero-length records, IPv6 operations, prequeue behavior, and payload-size controls across multiple TLS versions and ciphers.

## Important APIs/Data Structures

- `struct tls_crypto_info_keys` is a union wrapper around all supported `struct tls12_crypto_info_*` variants plus a `len` field for the active cipher structure size.
- `tls_crypto_info_init` fills crypto-info structures for TLS 1.2 or TLS 1.3 and ciphers including AES-GCM, AES-CCM, ChaCha20-Poly1305, SM4, and ARIA.
- `ulp_sock_pair` creates a connected TCP socket pair and installs `TCP_ULP` `"tls"` on both ends when available.
- `tls_send_cmsg`, `__tls_recv_cmsg`, and `tls_recv_cmsg` exercise TLS record-type ancillary data through `SOL_TLS`, `TLS_SET_RECORD_TYPE`, and `TLS_GET_RECORD_TYPE`.
- kselftest harness fixtures include `tls_basic`, parameterized `tls`, `zero_len`, and `tls_err`.
- Raw TLS record fixtures in `struct raw_rec` allow deterministic zero-length and malformed-record receive tests.

## Control Flow

The test harness constructor reads `/proc/sys/crypto/fips_enabled` so non-FIPS ciphers can be skipped in FIPS mode. `TEST_HARNESS_MAIN` drives all `TEST`, `TEST_F`, and fixture variants.

Basic tests verify plaintext operation with ULP but no keys, invalid cipher/version rejection, record sequence wrap handling, rekey setup, disconnect behavior, and non-established socket errors. The main `tls` fixture configures TX on one socket and RX on the peer for each TLS/cipher variant, then tests `send`, `sendmsg`, `recv`, `recvmsg`, `sendfile`, `splice`, `MSG_MORE`, `MSG_EOR`, `MSG_PEEK`, `SO_RCVLOWAT`, bidirectional operation, polling, blocking/nonblocking large transfers, multiprocess readers/writers, control records, shutdown, getsockopt, EFault-like iov behavior, TLS 1.3 KeyUpdate/rekey sequences, and rekey interactions with poll and splice.

The `zero_len` fixture injects precomputed raw TLS AES-CCM records to check how zero-length data and control records are surfaced. The `tls_err` fixture uses separate encrypted/decrypted socket pairs to feed corrupted or partial records into RX paths and validates errors such as `EMSGSIZE`, `EBADMSG`, `EAGAIN`, poll/epoll readiness, and timeout behavior. Standalone tests cover `TLS_TX_MAX_PAYLOAD_LEN`, `TLS_RX_EXPECT_NO_PAD`, IPv6 socket operations, prequeued data when TLS is installed after data arrival, and data-steal behavior around receive waiters.

## Dependencies

The file depends on Linux TLS UAPI headers, TCP ULP support, `kselftest_harness.h`, common POSIX socket/file APIs, `sendfile`, `splice`, `vmsplice`, `epoll`, `poll`, `fork`, and `/proc/sys/crypto/fips_enabled`. Kernel TLS support may be absent; many tests then skip after `TCP_ULP` returns `ENOENT`.

## Integration Points

The test directly exercises the kernel TLS ULP implementation through `setsockopt(IPPROTO_TCP, TCP_ULP, "tls")`, `setsockopt(SOL_TLS, TLS_TX|TLS_RX|TLS_TX_MAX_PAYLOAD_LEN|TLS_RX_EXPECT_NO_PAD)`, `getsockopt(SOL_TLS, ...)`, stream I/O syscalls, pipe splice paths, and readiness APIs. It also integrates with kselftest's fixture and variant framework to expand coverage across cipher/version combinations.

## Risks

The suite is intentionally large and can be sensitive to kernel crypto configuration, FIPS mode, available ciphers, and timing in fork/poll tests. Some stress cases use large transfers and many child processes, which can be expensive on constrained systems. Several tests intentionally corrupt TLS records or use unusual ancillary data, so failures require distinguishing expected kernel errors from harness or environment issues.

## Test/Build Signals

Build success requires the net selftest build environment and kernel TLS headers. Runtime output comes from the kselftest harness, with skipped tests when TLS ULP or FIPS-compatible ciphers are unavailable. Strong success signals include all fixture variants passing across send/recv, splice/sendfile, rekey, error, zero-length, and standalone socket-option tests without unexpected errno mismatches.
