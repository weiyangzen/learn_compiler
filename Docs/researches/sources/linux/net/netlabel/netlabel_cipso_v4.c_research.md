# Research: sources/linux/net/netlabel/netlabel_cipso_v4.c

## Purpose
`netlabel_cipso_v4.c` implements the NetLabel generic netlink interface for CIPSOv4 DOI management. It creates, lists, dumps, and removes CIPSOv4 DOI definitions and keeps NetLabel domain mappings consistent when a DOI is deleted.

## Important APIs/Data Structures
- `netlbl_cipsov4_genl_init()` registers the `NETLBL_NLTYPE_CIPSOV4_NAME` family.
- `netlbl_cipsov4_add_common()` parses DOI and tag-list attributes.
- `netlbl_cipsov4_add_std()` builds `CIPSO_V4_MAP_TRANS` translation maps for levels and categories.
- `netlbl_cipsov4_add_pass()` and `netlbl_cipsov4_add_local()` build simpler DOI definitions.
- `struct netlbl_cipsov4_doiwalk_arg` supports DOI dump callbacks.
- `netlbl_cipsov4_genl_policy` validates DOI, mapping type, tags, MLS levels, and MLS categories.

## Control Flow
ADD requires DOI and mapping type, then dispatches by `CIPSO_V4_MAP_TRANS`, `CIPSO_V4_MAP_PASS`, or `CIPSO_V4_MAP_LOCAL`. Translation ADD does two passes over nested level/category lists: first sizing arrays, then filling bidirectional local-to-CIPSO and CIPSO-to-local maps. LIST allocates a reply, fetches the DOI under RCU, emits tags and translation maps, and retries with larger skb buffers for large maps. LISTALL walks all DOI definitions and emits multipart DOI/type entries. REMOVE first walks the domain hash to remove mappings referencing the DOI, then removes the DOI from the CIPSO engine.

## Dependencies
The file depends on `<net/cipso_ipv4.h>` for DOI structures and engine APIs, generic netlink for user-space command handling, `netlabel_domainhash` for mapping cleanup, `netlabel_user` for audit identity, and `netlabel_mgmt` for protocol accounting.

## Integration Points
User-space NetLabel CIPSO commands enter through this generic netlink family. `netlabel_mgmt.c` can map domains to CIPSO DOI definitions created here. `netlabel_kapi.c` later uses those domain mappings to label sockets and packets through CIPSOv4 helpers.

## Risks
Nested netlink parsing is complex and has several size and presence checks; malformed or incomplete level/category lists should fail with `-EINVAL`. The LIST retry limit is a fixed guess, so unusually large DOI maps could still fail. DOI removal must not leave domain hash entries holding stale DOI references.

## Test/Build Signals
Exercise ADD/LIST/LISTALL/REMOVE for all three mapping types. For translation maps, test sparse level/category mappings, invalid values over `CIPSO_V4_MAX_*`, missing nested attributes, and large mappings that trigger LIST retry.
