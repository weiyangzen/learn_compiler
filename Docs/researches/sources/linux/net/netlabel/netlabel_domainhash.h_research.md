# Research: sources/linux/net/netlabel/netlabel_domainhash.h

## Purpose
`netlabel_domainhash.h` defines the shared data model and function prototypes for NetLabel domain mappings.

## Important APIs/Data Structures
- `NETLBL_DOMHSH_BITSIZE` sets the default hash size exponent.
- `struct netlbl_dommap_def` stores a mapping type and a union of address selector list, CIPSO DOI, or CALIPSO DOI.
- `struct netlbl_domaddr_map` owns IPv4 and IPv6 selector lists.
- `struct netlbl_domaddr4_map` and `struct netlbl_domaddr6_map` embed address-list nodes with per-selector mapping definitions.
- `struct netlbl_dom_map` stores domain string, family, mapping definition, validity flag, list linkage, and RCU head.
- Prototypes cover add/remove/default/lookup/walk operations.

## Control Flow
The header models two lookup modes: whole-domain mappings and address-selected mappings. Callers add complete `netlbl_dom_map` objects, remove either whole mappings or individual address selectors, and perform RCU-protected lookups by domain and family/address.

## Dependencies
It includes Linux type, RCU, and list definitions plus `netlabel_addrlist.h`. The union members require callers to understand CIPSOv4 and CALIPSO DOI ownership even though the concrete types are declared elsewhere.

## Integration Points
This header is included by NetLabel management, kernel API, CIPSOv4, CALIPSO, and unlabeled support code. It is the shared contract binding user-space configuration to runtime packet labeling decisions.

## Risks
The structures expose ownership-sensitive pointers directly. Callers must initialize list heads, set `family`, `def.type`, and DOI pointers consistently, and hold RCU read locks around lookup results.

## Test/Build Signals
Compilation verifies that all users agree on mapping structure layout. Functional signals include correct behavior for `AF_INET`, `AF_INET6`, and `AF_UNSPEC` mappings, plus IPv6-disabled builds where AF6 APIs are conditionally compiled.
