# Research: sources/linux/net/netlabel/netlabel_unlabeled.h

## Purpose
`netlabel_unlabeled.h` defines the NetLabel unlabeled generic netlink ABI and exposes initialization, static-label management, packet attribute lookup, and default-configuration functions.

## Important APIs/Data Structures
- Command enum covers ACCEPT, LIST, STATICADD, STATICREMOVE, STATICLIST, STATICADDDEF, STATICREMOVEDEF, and STATICLISTDEF.
- Attribute enum covers accept flag, IPv4/IPv6 address and mask, interface name, and LSM security context.
- `NETLBL_UNLHSH_BITSIZE` sets the default unlabeled interface hash size exponent.
- Public prototypes include `netlbl_unlabel_genl_init()`, `netlbl_unlabel_init()`, `netlbl_unlhsh_add/remove()`, `netlbl_unlabel_getattr()`, and `netlbl_unlabel_defconf()`.

## Control Flow
The header documents how user-space creates interface-specific or default static labels and controls global acceptance of unmatched unlabeled packets. Static entries always require exactly one address family and, for add operations, a security context.

## Dependencies
It includes `<net/netlabel.h>` for shared NetLabel types. IPv6 behavior is implemented conditionally in the `.c` file but the ABI lists IPv6 attributes regardless.

## Integration Points
`netlabel_unlabeled.c` implements this interface. `netlabel_kapi.c` uses static-label management and packet fallback lookup. `netlabel_user.c` initializes the netlink family during NetLabel startup.

## Risks
The command and attribute enums form user-space ABI. Callers of `netlbl_unlhsh_add/remove()` must provide an address length that exactly matches IPv4 or IPv6 structure sizes.

## Test/Build Signals
Build signals include policy-array bounds matching `NLBL_UNLABEL_A_MAX`. Runtime ABI checks should cover all static-label commands, LIST replies, and accept flag values limited to 0 or 1.
