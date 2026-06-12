# Research: sources/linux/include/net/netfilter/nf_conntrack_helper.h

## Purpose
This header defines conntrack helper registration and per-connection helper state for protocols that inspect control traffic and create expectations.

## Important APIs and Data Structures
`struct nf_conntrack_helper` describes helper name, tuple, policy, queue number, data length, module, help/destroy/from_nlattr/to_nlattr callbacks, and users. `struct nf_conn_help` stores the helper pointer, expectation list, sequence, status, and variable data. APIs find/try/get/put helpers, initialize/register/unregister one or many helpers, add helper extensions, assign helpers to conntracks, invoke helpers on skbs, add helpers by name, destroy helper state, access helper data, initialize/finalize helper core, handle broadcast helpers, log helper issues, and register expectation functions. NAT helper registration APIs are also declared.

## Control Flow
A helper registers its descriptor and policy. Conntrack assignment attaches `nf_conn_help` to a connection, then packet processing calls the helper's `help()` callback, which may create expectations. Unregister removes helper availability and destroy callbacks clean per-connection helper state.

## Dependencies
It depends on conntrack tuples, expectations, extensions, sk_buffs, modules, netlink attributes, NAT helper support, and helper hash tables.

## Integration Points
It integrates application-level protocol helpers, NAT helpers, expectation management, ctnetlink configuration, and conntrack packet processing.

## Risks
Helpers parse packet payloads and can affect firewall classification, so parser robustness is critical. Module reference counting, helper data size, expectation policy limits, and unregister cleanup must be correct.

## Test and Build Signals
Build signals are helper modules and NAT helper combinations compiling. Runtime signals include helper auto/manual assignment, expectation creation, helper packet callbacks, netlink attribute round trips, and clean unregister without active-use leaks.
