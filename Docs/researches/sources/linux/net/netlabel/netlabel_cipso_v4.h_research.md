# Research: sources/linux/net/netlabel/netlabel_cipso_v4.h

## Purpose
`netlabel_cipso_v4.h` defines the NetLabel CIPSOv4 generic netlink ABI and exposes the component initialization function.

## Important APIs/Data Structures
- Command enum: `NLBL_CIPSOV4_C_ADD`, `REMOVE`, `LIST`, and `LISTALL`.
- Attribute enum covers DOI, mapping type, tag entries, tag list, MLS level mappings, and MLS category mappings.
- `NLBL_CIPSOV4_A_MAX` bounds policy arrays and validation.
- `netlbl_cipsov4_genl_init()` registers the CIPSOv4 generic netlink family.

## Control Flow
The header documents required payloads. ADD always needs DOI, mapping type, and tag list. Translation mapping additionally requires level/category mapping lists, while pass and local mappings do not. LIST and LISTALL mirror these structures in replies.

## Dependencies
It includes `<net/netlabel.h>` and relies on CIPSO constants from `<net/cipso_ipv4.h>` in the implementation and comments. Netlink attribute numbers are consumed by `netlabel_cipso_v4.c` and user-space NetLabel tools.

## Integration Points
`netlabel_user.c` initializes the CIPSOv4 netlink family through this header. Management and kernel API code rely on CIPSO DOI definitions created via this ABI.

## Risks
The ABI is order-sensitive: changing enum values would break user space. The comment spelling and strictness are less important than preserving exact attribute semantics expected by the implementation.

## Test/Build Signals
Build failures would appear wherever the enum names are used in policy arrays and command handlers. ABI tests should verify that nested tag, level, and category attributes accepted by user-space tools match these definitions.
