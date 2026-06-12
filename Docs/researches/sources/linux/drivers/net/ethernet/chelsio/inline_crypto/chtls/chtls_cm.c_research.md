# Research: sources/linux/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_cm.c

## Purpose
This file implements CHTLS connection management. It handles listen server setup/teardown, passive open acceptance, child socket creation, established handoff, receive-side CPL dispatch, close/abort state transitions, resource release, and write-request acknowledgements.

## Important APIs/Data Structures
- `chtls_listen_start()` and `chtls_listen_stop()` create and remove Chelsio hardware listen servers.
- `chtls_pass_accept_req()` and `chtls_pass_accept_request()` process passive open requests and create child sockets.
- `chtls_pass_establish()` completes establishment and moves accepted children onto the parent accept queue.
- `chtls_close()`, `chtls_disconnect()`, `chtls_shutdown()`, and `chtls_destroy_sock()` replace TCP protocol operations for offloaded sockets.
- `chtls_handlers[]` maps CPL opcodes to CHTLS handlers.
- `listen_ctx`, `listen_info`, `chtls_sock`, and request sockets tie hardware STIDs/TIDs to Linux listen and child sockets.

## Control Flow
Listening begins by finding an adapter-owned netdev, allocating an STID, adding the socket to a listen hash, optionally installing IPv6 CLIP state, and issuing `cxgb4_create_server()` or `cxgb4_create_server6()`. Incoming `CPL_PASS_ACCEPT_REQ` is routed through the listener backlog, builds a request socket, creates a child TCP socket, resolves route/neighbour/L2T state, installs CHTLS protocol ops, inserts the hardware TID, queues the child in a synthetic SYN queue, and sends `CPL_PASS_ACCEPT_RPL`.

When `CPL_PASS_ESTABLISH` arrives, the child receives WR credits, TCP sequence state is initialized, and the child moves to the parent accept queue unless the listener is full or gone. RX data, TLS PDU data, TLS completion headers, peer close, abort, close replies, FW ACKs, and TCB replies are dispatched through `chtls_handlers[]` and usually processed under `process_cpl_msg()`.

Close paths follow the `new_state[]` transition table, issue close or abort CPLs, purge receive/write queues, return resources, and eventually restore/destroy sockets.

## Dependencies
The file depends on Linux TCP internals, request sockets, routing, neighbour lookup, IPv6 routing, CLIP, VLAN real devices, Chelsio TID/STID and L2T APIs, CPL structures, and CHTLS helpers from `chtls.h` and `chtls_cm.h`.

## Integration Points
It integrates hardware passive-open flow with Linux listen/accept queues. It also provides the CPL handler table used by `chtls_main.c`, and the lifecycle/protocol operations installed by `chtls_install_cpl_ops()`.

## Risks
This is a high-risk lifetime file. Request sockets, child sockets, TIDs, STIDs, module refs, L2T entries, CLIP entries, and accept queue membership must be released exactly once. Backlog paths must handle sockets owned by users. Abort races between SYN_RECV children and listener teardown are subtle. WR ACK accounting controls TX progress and can deadlock or leak skbs if credits are mishandled.

## Test/Build Signals
Test signals include successful listen start/stop for IPv4 and IPv6, accepted TLS TOE connections reaching `TCP_ESTABLISHED`, correct cleanup on listener close, no leaked TIDs/STIDs, correct `CPL_FW4_ACK` credit return, and expected behavior under abort, peer close, full accept queue, and route/L2T failure cases.
