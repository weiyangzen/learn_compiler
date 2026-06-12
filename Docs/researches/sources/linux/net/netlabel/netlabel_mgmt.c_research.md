# Research: sources/linux/net/netlabel/netlabel_mgmt.c

## Purpose
`netlabel_mgmt.c` implements the generic NetLabel management netlink family for domain mappings, defaults, supported protocols, and protocol version reporting.

## Important APIs/Data Structures
- `atomic_t netlabel_mgmt_protocount` counts configured labeled/static protocol entries for `netlbl_enabled()`.
- `netlbl_mgmt_genl_init()` registers the management family.
- `netlbl_mgmt_add_common()` parses ADD and ADDDEF messages into `struct netlbl_dom_map` objects.
- `netlbl_mgmt_listentry()` serializes a domain mapping or address-selector mapping to netlink attributes.
- Command handlers implement ADD, REMOVE, LISTALL, ADDDEF, REMOVEDEF, LISTDEF, PROTOCOLS, and VERSION.
- `netlbl_mgmt_genl_policy` defines accepted attribute types for the family.

## Control Flow
ADD requires domain and protocol; ADDDEF omits the domain. Both use `netlbl_mgmt_add_common()` to resolve DOI references, validate address-family/address-selector consistency, optionally build selector lists, and add the result to the domain hash. REMOVE deletes a named domain for all families. LISTALL walks the domain hash with skip counters for multipart dumps. LISTDEF returns the default mapping for a requested family. PROTOCOLS streams supported NetLabel protocol IDs, and VERSION replies with `NETLBL_PROTO_VERSION`.

## Dependencies
The file depends on generic netlink, NetLabel domain hash, NetLabel audit identity helpers, CIPSOv4 DOI APIs, CALIPSO DOI APIs when IPv6 is enabled, and address-list traversal macros.

## Integration Points
This is the primary user-space administrative interface for domain mappings. The mappings it creates are consumed by `netlabel_kapi.c` during LSM socket and packet labeling. The protocol count is shared with `netlabel_kapi.c`, CIPSOv4, CALIPSO, and unlabeled static-label code.

## Risks
The code manually validates mixed IPv4/IPv6 selector attributes and must keep DOI reference cleanup correct on every failure path. LISTALL/LISTDEF serialization must remain consistent with the documented ABI in the header. Non-strict generic netlink validation means handlers must reject malformed combinations explicitly.

## Test/Build Signals
Exercise ADD/ADDDEF for unlabeled, CIPSOv4, CALIPSO, and address-selector mappings; REMOVE/REMOVEDEF; LISTALL pagination; LISTDEF by family; PROTOCOLS with and without IPv6; and VERSION response value.
