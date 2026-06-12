# Research: sources/linux/net/netlabel/netlabel_mgmt.h

## Purpose
`netlabel_mgmt.h` defines the generic netlink ABI for NetLabel management commands and exposes the management initialization function and configured-protocol counter.

## Important APIs/Data Structures
- Command enum includes ADD, REMOVE, LISTALL, ADDDEF, REMOVEDEF, LISTDEF, PROTOCOLS, and VERSION.
- Attribute enum includes domain, protocol, version, CIPSO DOI, CALIPSO DOI, IPv4/IPv6 address and mask, selector nesting, and address family.
- `NLBL_MGMT_A_MAX` bounds implementation policy arrays.
- `netlbl_mgmt_genl_init()` registers the family.
- `extern atomic_t netlabel_mgmt_protocount` is the global protocol-count signal.

## Control Flow
The header documents the payload contract for all management operations. Domain-specific operations use `NLBL_MGMT_A_DOMAIN`; default operations omit it. Address-selector mappings are represented through nested selector lists, while protocol-specific DOI attributes bind mappings to CIPSOv4 or CALIPSO.

## Dependencies
It includes `<net/netlabel.h>` and `<linux/atomic.h>`. Concrete DOI lookup and domain hash behavior is implemented by the corresponding `.c` files.

## Integration Points
`netlabel_mgmt.c` implements the ABI. `netlabel_kapi.c`, CIPSOv4, CALIPSO, and unlabeled code share `netlabel_mgmt_protocount` to indicate whether NetLabel has active protocol/static-label configuration.

## Risks
The enum values are user-space ABI and must remain stable. Protocol count is global and not namespace-specific, matching the surrounding NetLabel design but requiring balanced increments/decrements across subsystems.

## Test/Build Signals
Build checks catch policy-array size mismatches. ABI tests should verify management commands encode/decode the exact attributes described here, including nested selector lists and optional family attributes.
