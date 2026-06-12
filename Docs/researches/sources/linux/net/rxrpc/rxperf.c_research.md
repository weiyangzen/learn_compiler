# Research: sources/linux/net/rxrpc/rxperf.c

## Purpose
This file implements an in-kernel rxperf test server module. It listens on RxRPC service 147/UDP port 7009, accepts performance-test calls, reads request parameters, discards or receives request payloads, sends zero-filled replies plus a magic cookie, and provisions rxkad/rxgk test server keys.

## Important APIs and Data Structures
Important structures are `struct rxperf_proto_params` and `struct rxperf_call`. State is tracked with `enum rxperf_call_state`. Key functions include `rxperf_open_socket()`, `rxperf_close_socket()`, `rxperf_charge_preallocation()`, `rxperf_deliver_to_call()`, `rxperf_extract_data()`, `rxperf_deliver_param_block()`, `rxperf_deliver_request()`, `rxperf_process_call()`, `rxperf_add_rxkad_key()`, optional `rxperf_add_yfs_rxgk_key()`, `rxperf_init()`, and `rxperf_exit()`.

## Control Flow
Module init creates a workqueue, allocates a server keyring, installs rxkad and optional yfs-rxgk keys, opens an AF_RXRPC kernel socket, sets minimum security to ENCRYPT, binds/listens, registers callbacks, and precharges accept slots. New call notifications queue preallocation. Per-call work receives a fixed parameter block, validates version, decodes operation type and sizes, discards request payload, verifies terminal magic-cookie data, sets transmit length, sends zero pages for the reply, sends the final magic cookie, then waits for final ACK/life check before shutdown and freeing.

## Dependencies
This module depends on AF_RXRPC kernel APIs, keyring APIs, Kerberos enctype lookup for RxGK test keys, workqueues, kernel sockets, zero pages, RxRPC trace enums, and security modules selected by `CONFIG_RXKAD`/`CONFIG_RXGK`.

## Integration Points
It is built as `obj-$(CONFIG_RXPERF)` and initialized with `late_initcall()` so networking is available. It exercises kernel receive/send helpers, accept precharging, notifications, security keyrings, call abort/shutdown, and optional RxGK server-key parsing.

## Risks
This is test infrastructure but runs in kernel context. The socket is IPv6/PF_INET6 and may rely on IPv6 RxRPC support. Hard-coded test secrets are for performance testing only. Workqueue and call lifetime handling must avoid use-after-free when calls are requeued or completed. Minimum security ENCRYPT requires matching client credentials.

## Test and Build Signals
Build signals include `CONFIG_RXPERF`, `CONFIG_AF_RXRPC`, `CONFIG_RXKAD`, and optional `CONFIG_RXGK`. Runtime signals include module init logs, listening on port 7009/service 147, accepted rxperf SEND/RECV/RPC operations, encrypted security negotiation, reply magic cookie delivery, preallocation replenishment, and clean socket/workqueue/keyring teardown on module exit.
