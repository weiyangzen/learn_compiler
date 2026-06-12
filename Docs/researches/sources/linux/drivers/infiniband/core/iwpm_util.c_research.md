# Research: sources/linux/drivers/infiniband/core/iwpm_util.c

## Purpose

`iwpm_util.c` provides shared utility state for the iWARP Port Mapper protocol. It owns local mapping and remote-info hash tables, tracks in-flight netlink requests, stores per-client registration state, compares and hashes socket addresses, builds/parses RDMA netlink messages, and replays mapping information to a userspace daemon.

## Important APIs/Data Structures

- Initialization and teardown are `iwpm_init()` and `iwpm_exit()`.
- Mapping cache APIs are `iwpm_create_mapinfo()`, `iwpm_remove_mapinfo()`, `iwpm_send_mapinfo()`, and `iwpm_mapinfo_available()`.
- Remote peer cache APIs are `iwpm_add_remote_info()` and `iwpm_get_remote_info()`.
- Request APIs are `iwpm_get_nlmsg_request()`, `iwpm_find_nlmsg_request()`, `iwpm_wait_complete_req()`, `iwpm_free_nlmsg_request()`, and `iwpm_get_nlmsg_seq()`.
- Registration APIs are `iwpm_get_registration()`, `iwpm_set_registration()`, and `iwpm_check_registration()`.
- Message helpers are `iwpm_create_nlmsg()`, `iwpm_parse_nlmsg()`, `iwpm_compare_sockaddr()`, `iwpm_print_sockaddr()`, and `iwpm_send_hello()`.
- Static state includes `iwpm_nlmsg_req_list`, `iwpm_hash_bucket`, `iwpm_reminfo_bucket`, locks for each, and `iwpm_admin`.

## Control Flow

`iwpm_init()` allocates fixed-size hash bucket arrays for local mapinfo and remote info, then marks the netlink client registration undefined. `iwpm_exit()` frees all entries from both tables, frees the bucket arrays, and resets registration state.

Local mappings are stored by `iwpm_create_mapinfo()`, which copies local and mapped socket addresses into an `iwpm_mapping_info`, computes a combined hash bucket, and links the entry under `iwpm_mapinfo_lock`. `iwpm_remove_mapinfo()` hashes the same address pair, searches for a mapped-address match, unlinks it, and frees it. `iwpm_send_mapinfo()` walks all mapinfo buckets for a client, batches multiple `RDMA_NL_IWPM_MAPINFO` messages into skbs, emits `NLMSG_DONE` markers, limits the number of skbs, and finally sends a mapinfo count message.

Remote info follows the same pattern with a smaller hash. `iwpm_add_remote_info()` stores mapped local/mapped remote/original remote tuples, while `iwpm_get_remote_info()` finds the tuple for an incoming passive connection, copies the original remote address to the caller, removes the cache entry, and frees it.

In-flight netlink requests are list entries with a kref and semaphore. Allocation inserts into the request list, initializes two references, stores sequence/client metadata, and takes the semaphore so waiters block. Callback handlers find requests by sequence, take a temporary kref, set completion fields, drop the callback reference, and release the semaphore. `iwpm_wait_complete_req()` waits up to `IWPM_NL_TIMEOUT`, returns either timeout/error code/success, and drops the caller reference.

Message helpers allocate fixed-size skbs, put RDMA netlink headers, validate and parse attributes, compare IPv4/IPv6 addresses plus ports, and send hello/mapinfo-count responses.

## Dependencies

The file depends on Linux hlist, spinlocks, semaphores, kref, jhash, netlink parsing, socket address types, skb allocation, and RDMA netlink helpers. It uses IWPM constants and structures declared by `<rdma/iw_portmap.h>` and the local header `iwpm_util.h`.

## Integration Points

- `iwpm_msg.c` uses this file for request lifecycle, message construction, parsing, registration state, and mapinfo/remote-info cache access.
- `iwcm.c` indirectly relies on mapinfo and remote-info storage to translate addresses during active and passive connection setup.
- Userspace daemon restart handling uses `iwpm_send_mapinfo()` to repopulate daemon state from the kernel cache.

## Risks

- Hash buckets are global pointers freed at exit; callers must not access IWPM utilities after `iwpm_exit()`.
- `free_hash_bucket()` and `free_reminfo_bucket()` assume the bucket arrays are non-NULL, so repeated exit without init would be unsafe.
- Request objects use a two-reference kref protocol; missing callback completion or incorrect extra puts can leak or prematurely free requests.
- `iwpm_send_mapinfo()` unlocks and relocks while batching skbs, so concurrent mapinfo changes may affect replay contents.
- Address hashing permits equal local/mapped hash when port mapper is unavailable; lookup still compares full sockaddr values where needed.

## Test/Build Signals

- Build requires netlink, jhash, hlist, semaphore, kref, and RDMA netlink support.
- Tests should cover init/exit, IPv4 and IPv6 mapinfo insert/remove, remote info one-shot lookup/removal, request timeout and callback completion, mapinfo batching limits, parse failures for missing attributes, and ABI-dependent inclusion of map flags.
