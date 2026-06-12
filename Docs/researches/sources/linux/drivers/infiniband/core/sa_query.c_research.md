# Research: sources/linux/drivers/infiniband/core/sa_query.c

## Purpose

`sa_query.c` implements InfiniBand Subnet Administration query support. It manages SA MAD agents per device port, builds and parses SA records, submits queries over MAD or optional local-service netlink resolution, handles cancellations/timeouts, caches class port info, and exposes public helpers for path, service, multicast member, and GUID info queries.

## Important APIs/Data Structures

- `struct ib_sa_device` owns per-device SA state and an event handler.
- `struct ib_sa_port` owns a MAD agent, cached SM address handle, class port info cache, and update work.
- `struct ib_sa_query` is the common query core with callbacks, MAD buffer, client reference, id, flags, netlink list node, and timeout state.
- Record descriptor tables (`path_rec_table`, `opa_path_rec_table`, `mcmember_rec_table`, `ib_classport_info_rec_table`, `opa_classport_info_rec_table`, `guidinfo_rec_table`, and `service_rec_table`) drive `ib_pack()`/`ib_unpack()`.
- Public APIs include `ib_sa_path_rec_get()`, `ib_sa_service_rec_get()`, `ib_sa_mcmember_rec_query()`, `ib_sa_guid_info_rec_query()`, `ib_sa_cancel_query()`, `ib_init_ah_attr_from_path()`, pack/unpack helpers, `ib_sa_init()`, and `ib_sa_cleanup()`.

## Control Flow

Initialization registers the `sa` IB client, initializes multicast support, creates an ordered netlink SA workqueue, and seeds transaction ids. When a capable RDMA device is added, `ib_sa_add_one()` registers a GSI MAD agent per SA-capable port, initializes work items, registers an event handler, and builds the initial SM address handle through `update_sm_ah()`.

Query submission allocates a query-specific wrapper, gets the current SM AH, creates a send MAD, packs the requested record into `mad->data`, stores the query in the global XArray, and sends it via `send_mad()`. Path queries may use OPA records, convert OPA to IB when needed, or attempt local-service netlink resolution before falling back to MAD.

Completions flow through MAD send and receive handlers. Receive handlers decode records and invoke query callbacks. Send completions remove the query from the XArray, free the MAD and SM AH reference, drop the client reference, and call the query release function. Cancellation either marks a pending netlink request for timeout handling or cancels the MAD send buffer.

## Dependencies

- MAD APIs: `ib_register_mad_agent()`, `ib_create_send_mad()`, `ib_post_send_mad()`, `ib_cancel_mad()`, and RMPP receive support.
- Packing helpers from `packer.c`.
- RDMA address/path helpers for AH construction, OPA conversion, RoCE route resolution, and GID attribute references.
- Netlink local service APIs under `RDMA_NL_LS`.
- Workqueues, XArray, spinlocks, krefs, completions, and random transaction-id seeding.

## Integration Points

Connection managers and ULPs call path and service query APIs to resolve routes and services. Multicast logic calls the member-record API. Address handle creation from path records feeds QP and MAD send paths. Device event handling keeps SM AH and class port info current across port active/error, LID, PKey, SM, and client reregister events.

## Risks

- Query lifetime spans XArray storage, MAD callbacks, netlink lists, client references, and release callbacks; any mismatch can leak or use freed queries.
- Netlink local-service fallback must preserve callback semantics and cancel behavior when local resolution times out or returns errors.
- OPA path support depends on cached class port info; stale or missing cache changes whether OPA records are allowed or converted.
- `ib_unpack_service_rmpp()` reconstructs service records across RMPP MAD fragments, so length and fragment-boundary handling is sensitive.
- SM AH invalidation on events must synchronize with queries taking AH references.

## Test/Build Signals

- Build signals include exported SA symbols and successful linkage with multicast and CM users.
- Runtime tests should cover path record get, service table get, multicast member get/set/delete, GUID info methods, query cancellation, and timeout paths.
- OPA and IB path record tests should verify packing, conversion, and class port info retry behavior.
- Netlink local-service tests should cover good responses, error responses, no listener fallback, timeout fallback, and set-timeout handling.
