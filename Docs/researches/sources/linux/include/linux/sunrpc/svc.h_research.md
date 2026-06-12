# Research: sources/linux/include/linux/sunrpc/svc.h

## Purpose
Declares the SUNRPC server framework: services, thread pools, request contexts, program/version/procedure tables, server lifecycle, and server-side XDR helpers.

## Important APIs/data structures
`struct svc_pool`, `svc_serv`, `svc_rqst`, `svc_deferred_req`, `svc_process_info`, `svc_program`, `svc_version`, and `svc_procedure` are central. APIs create/destroy services, bind/register transports, manage pooled threads, process requests/backchannel requests, reserve reply space, handle pages, and initialize server XDR streams.

## Control flow
A service creates pools and transports, worker threads receive into `svc_rqst`, authenticate, initialize decode streams, dispatch a program/version/procedure, encode replies into `rq_res`, reserve auth slack, send responses, and release/refill request and response pages.

## Dependencies
Depends on sockets, XDR, client auth declarations, server auth, lightweight queues, wait/kthread primitives, MM pages, folio batches, cache requests, and optional backchannel support.

## Integration points
Used by NFSD, lockd, rpcbind-adjacent service registration, server transports, server auth, and RPC/RDMA/socket receive/send paths.

## Risks
Page-array ownership is subtle across TCP reassembly, RDMA Read I/O, and response splicing. Thread pool stop flags, deferred requests, auth slack, and XDR head/page/tail layout must stay consistent.

## Test/build signals
NFSD/lockd server tests, UDP/TCP/RDMA service traffic, pooled thread scaling, request deferral, page leak checks, and XDR encode/decode warnings are important signals.
