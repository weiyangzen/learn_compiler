# Research: sources/linux/net/netlabel/netlabel_calipso.h

## Purpose
`netlabel_calipso.h` defines the private NetLabel CALIPSO control-plane contract used by the CALIPSO implementation and the rest of the NetLabel subsystem.

## Important APIs/Data Structures
- Command enum: `NLBL_CALIPSO_C_ADD`, `REMOVE`, `LIST`, and `LISTALL`.
- Attribute enum: `NLBL_CALIPSO_A_DOI` and `NLBL_CALIPSO_A_MTYPE`.
- `NLBL_CALIPSO_A_MAX` bounds netlink policy arrays.
- `netlbl_calipso_genl_init()` registers the generic netlink family; it is an inline no-op without IPv6.
- DOI, socket, request-socket, sk_buff, option, and cache function prototypes provide the CALIPSO-facing API surface.

## Control Flow
The header describes the expected message payloads for user-space CALIPSO management. ADD creates DOI mappings, REMOVE deletes them, LIST returns one DOI definition, and LISTALL dumps all DOIs with multipart netlink replies.

## Dependencies
The header includes `<net/netlabel.h>` and `<net/calipso.h>`, so users see NetLabel security attributes and CALIPSO DOI types. It conditionally depends on `CONFIG_IPV6` for generic netlink registration.

## Integration Points
`netlabel_calipso.c` implements these prototypes. `netlabel_kapi.c`, `netlabel_mgmt.c`, `netlabel_domainhash.c`, and `netlabel_user.c` include this header to interact with CALIPSO DOI references and IPv6 labeling.

## Risks
The header exposes wrappers that can fail at runtime if no CALIPSO ops table is registered. Callers must respect reference ownership for DOI pointers returned by `calipso_doi_getdef()` and released by `calipso_doi_putdef()`.

## Test/Build Signals
Compiles should verify both IPv6-enabled and IPv6-disabled configurations. Message ABI compatibility depends on enum stability and `NLBL_CALIPSO_A_MAX` matching the implementation policy array.
