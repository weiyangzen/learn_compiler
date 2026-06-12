# Research: sources/linux/include/xen/interface/io/displif.h

## Purpose
This header defines the Xen paravirtual display protocol for richer display use cases than the legacy framebuffer ABI. It supports version negotiation, multiple connectors, dynamically created display buffers, framebuffer attach/detach, display configuration, page flips, EDID retrieval, and asynchronous page-flip events.

## Important APIs/Data Structures
Protocol constants include `XENDISPL_PROTOCOL_VERSION`, operation codes `XENDISPL_OP_*`, event code `XENDISPL_EVT_PG_FLIP`, XenStore field-name macros, and EDID limits. Request payloads include `xendispl_dbuf_create_req`, `xendispl_dbuf_destroy_req`, `xendispl_fb_attach_req`, `xendispl_fb_detach_req`, `xendispl_set_config_req`, `xendispl_page_flip_req`, and `xendispl_get_edid_req`. Shared buffer directories use `struct xendispl_page_directory`. Ring packets are `xendispl_req`, `xendispl_resp`, and `xendispl_evt`; `DEFINE_RING_TYPES(xen_displif, ...)` creates the request ring. `struct xendispl_event_page` and `XENDISPL_IN_RING_*` macros define async event delivery.

## Control Flow
XenBus setup starts with backend version advertisement, frontend version and connector transport publication, backend connection, and then frontend device creation. Non-connector-specific requests use connector 0's control ring. Display buffers are created, optionally backend-allocated, described by grant-reference page directories, attached as framebuffers, selected by config, and flipped. Backend-to-frontend events are produced on a separate event page.

## Dependencies
It includes `ring.h` and `grant_table.h`; the comments also rely on XenBus state names and XenStore conventions. It assumes `XEN_PAGE_SIZE` semantics for shared pages.

## Integration Points
It integrates with grant-table buffer sharing, event channels, XenStore configuration, display/DRM frontend drivers, and may coexist with the legacy `fbif` framebuffer interface.

## Risks
Cookie value 0 is invalid, but grant reference 0 is also treated as invalid by convention despite being technically valid. Multi-page directories require exact buffer-size calculations. EDID is protocol version 2 only. Recovery can leave frontend state in reconfiguring while clients drain.

## Test/Build Signals
Build signals include 64-byte request/response/event packet layouts and ring type generation. Runtime tests should cover version negotiation, multiple connectors, frontend and backend buffer allocation, page directory chaining, EDID fallback, page-flip events, and XenBus recovery paths.
