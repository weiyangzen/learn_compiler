# Research: sources/linux/include/net/tls.h

## Purpose
This header defines the kernel TLS internal state model for software TLS, device offload, record tracking, crypto parameters, strparser receive flow, resynchronization, and driver-facing TLS device operations.

## Important APIs/Data Structures
- TLS constants describe record payload limits, header/nonces/AAD/tag sizes, IV/salt/sequence limits, and configuration types (`TLS_SW`, `TLS_HW`, `TLS_HW_RECORD`).
- `struct tls_sw_context_tx` and `struct tls_sw_context_rx` hold software crypto, async work, pending records, receive parser state, queues, and wait state.
- `struct tls_context` is the per-socket central object containing protocol info, TX/RX configuration, crypto contexts, netdev, locks, flags, hooks, and lifetime state.
- `struct tls_offload_context_tx`, `struct tls_offload_context_rx`, and `struct tlsdev_ops` define hardware offload state and driver callbacks.
- Inline helpers retrieve TLS contexts, driver-private state, record sequence data, and offload status.

## Control Flow
TLS socket setup installs a `tls_context` under `icsk_ulp_data`, configures TX/RX software or hardware contexts, and hooks socket callbacks. TX paths build records, encrypt in software or hand off record metadata to the device, then track unacked/retransmitted records. RX paths parse records through `tls_strparser`, decrypt or ask device offload to resync, and queue decrypted data. Resync helpers mark requested sequence numbers and schedule driver/core synchronization.

## Dependencies
The file depends on TCP sockets, strparser, crypto AEAD, scatterlists, skb fragments, netdevice RCU, UAPI TLS crypto-info structures, workqueues, atomics, mutexes, and refcount/RCU lifetime patterns.

## Integration Points
It integrates with kTLS ULP setup, TCP send/receive paths, crypto API, network drivers exposing `tlsdev_ops`, device teardown, BPF/socket code that checks offload status, and TLS protocol metadata from `tls_prot.h`.

## Risks
RX/TX contexts have different lifetime and locking rules; mixing software and hardware degraded states can leak device resources or misreport offload status. Record sequence arithmetic, async crypto completion, partially sent records, and driver-state fixed-size buffers are sensitive to races and ABI drift. Resync requests use atomics and sequence numbers that drivers must interpret consistently.

## Test/Build Signals
Build should cover TLS software-only, device-offload, and disabled-device configurations. Runtime tests should exercise TLS 1.2/1.3 ciphers, async crypto, sendfile/zerocopy paths, RX parser stalls, key update, device add/delete, TX and RX resync, retransmit record lookup, and fallback after device down.
