# Research: sources/linux/include/rdma/ib_sa.h

## Purpose
`ib_sa.h` declares Subnet Administration record structures, component masks, client/query APIs, multicast join support, and helpers for IB, RoCE, and OPA path records.

## Important APIs/Data Structures
- Constants define SA class versions, methods, attribute IDs, selectors, multicast join states, and component masks for path, multicast member, service, and GUID info records.
- `struct sa_path_rec` stores common path fields plus a union for IB LID fields, RoCE resolved DMAC fields, or OPA LID/QoS fields.
- Other records include `sa_service_rec`, `ib_sa_mcmember_rec`, `ib_sa_guidinfo_rec`, `ib_sa_client`, `ib_sa_query`, and `ib_sa_multicast`.
- APIs register/unregister SA clients, cancel queries, get path/service/GUID info records, join/free multicast, get multicast member records, initialize AH attributes, and pack/unpack path and service records.
- Inline helpers convert GID/path record types, convert IB and OPA path records, check RoCE/OPA type, access LIDs/raw traffic, and manage RoCE DMACs.

## Control Flow
Consumers register an SA client, issue asynchronous path/service/GUID or multicast requests with timeout and callback, and optionally cancel outstanding queries. Multicast joins return a tracking object that must be freed. Path records can be converted before AH initialization or CM use depending on transport type.

## Dependencies
The header depends on Linux completion, compiler, atomic, netdevice helpers, IB verbs, MAD definitions, RDMA address helpers, and OPA address helpers.

## Integration Points
SA is central to RDMA CM, IB CM, address-handle creation, multicast setup, and user SA exports. It bridges subnet manager records with local verbs objects and transport-specific path details.

## Risks
Component masks must match fields actually populated in records. Async callbacks and query objects have lifetime constraints, especially around cancellation and client unregister. IB/OPA LID conversion can lose information if OPA high LIDs are not represented through GIDs. RoCE path records store resolved Ethernet DMACs and must not be treated like plain IB LID paths.

## Test/Build Signals
Build signals include SA, CM, and multicast consumers compiling. Runtime signals include path record query success/timeouts, service record pack/unpack round trips, multicast join/free behavior, AH initialization for IB/RoCE/OPA, and correct callback behavior during cancellation.
