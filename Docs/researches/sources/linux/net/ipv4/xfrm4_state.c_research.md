# Research: sources/linux/net/ipv4/xfrm4_state.c

## Purpose
This file registers the IPv4 address-family operations used by XFRM state handling. It is the compact bridge from generic XFRM state code to IPv4-specific output, transport finish, and local error callbacks.

## Important APIs/data structures
- `xfrm4_state_afinfo` is a `struct xfrm_state_afinfo` with family `AF_INET`.
- It sets `.proto = IPPROTO_IPIP`, `.output = xfrm4_output`, `.transport_finish = xfrm4_transport_finish`, and `.local_error = xfrm4_local_error`.
- `xfrm4_state_init()` registers this afinfo with `xfrm_state_register_afinfo()`.

## Control flow
There is one initialization path: `xfrm4_state_init()` is called from `xfrm4_init()` in `xfrm4_policy.c`, and it hands the static afinfo structure to generic XFRM state registration. After that, generic XFRM state processing can call back into the IPv4 implementations declared in sibling files.

## Dependencies
The file depends on `<net/xfrm.h>` and on the IPv4 XFRM functions supplied by `xfrm4_output.c` and `xfrm4_input.c`. It does not perform conditional logic itself.

## Integration points
This registration is required before IPv4 XFRM states can output packets, finish transport-mode input, or report local PMTU errors. It ties the family-level initialization sequence together with `xfrm4_policy.c`.

## Risks
Because the file is small, the main risk is ordering: `xfrm4_state_init()` must run as part of IPv4 XFRM initialization before states depend on AF-specific callbacks. Incorrect callback assignment would break all IPv4 IPsec state processing for that operation class.

## Test/build signals
Build validation is successful linkage of `xfrm4_output`, `xfrm4_transport_finish`, and `xfrm4_local_error`. Runtime validation appears through any IPv4 IPsec state that sends packets, receives transport-mode packets, or reports EMSGSIZE errors.
