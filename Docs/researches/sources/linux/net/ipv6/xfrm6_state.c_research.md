# Research: sources/linux/net/ipv6/xfrm6_state.c

## Purpose
Registers IPv6-specific XFRM state operations with the generic XFRM state subsystem.

## Important APIs/Data Structures
- `xfrm6_state_afinfo` declares AF_INET6 state behavior: protocol `IPPROTO_IPV6`, outbound path `xfrm6_output`, transport finish `xfrm6_transport_finish`, and local error `xfrm6_local_error`.
- `xfrm6_state_init()` registers the AF info.
- `xfrm6_state_fini()` unregisters it.

## Control Flow
Initialization consists of a single call to `xfrm_state_register_afinfo()`. Teardown calls `xfrm_state_unregister_afinfo()`. The registered callbacks are invoked later by generic XFRM when processing IPv6 states, finishing transport-mode packets, or reporting local errors.

## Dependencies
Depends on generic XFRM state registration and callback implementations from `xfrm6_output.c` and `xfrm6_input.c` as declared through included XFRM headers.

## Integration Points
Called by `xfrm6_init()`/`xfrm6_fini()` in `xfrm6_policy.c`. Provides the bridge from generic XFRM state machinery to IPv6-specific output, transport finish, and error behavior.

## Risks
The file is small, so risk is mostly callback registration correctness. Wrong callback pointers would redirect all IPv6 XFRM state processing. Init/fini order matters because other IPv6 XFRM components assume this AF info is present while registered.

## Test/Build Signals
Build signal is IPv6 XFRM state support. Runtime signal is any IPv6 IPsec state creation/use, especially transport-mode finish and outbound state processing.
