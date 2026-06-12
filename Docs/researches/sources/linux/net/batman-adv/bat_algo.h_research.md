# Research: sources/linux/net/batman-adv/bat_algo.h

## Purpose
`bat_algo.h` declares the routing algorithm registry interface used by BATMAN-adv core and individual algorithm implementations.

## Important APIs/Data Structures
It declares `batadv_routing_algo`, `batadv_algo_init`, `batadv_algo_get`, `batadv_algo_register`, `batadv_algo_select`, and `batadv_algo_dump`. The underlying algorithm operations structure is `struct batadv_algo_ops` from `main.h`.

## Control Flow
There is no runtime logic in the header. The intended sequence is registry initialization, algorithm registration by each algorithm module, algorithm lookup/selection for a mesh interface, and optional netlink dump.

## Dependencies
It includes `main.h`, `linux/netlink.h`, and `linux/skbuff.h` for BATMAN-adv private state and netlink dump signatures.

## Integration Points
`bat_algo.c` implements the declarations. `bat_iv_ogm.c` and `bat_v.c` register algorithms. Netlink code uses `batadv_algo_dump`, while mesh setup uses `batadv_algo_select` and the global `batadv_routing_algo`.

## Risks
This header is a central internal API; changes ripple into all routing algorithms and mesh setup. Because the global routing algorithm name is mutable through module parameters, consumers must not treat it as immutable configuration after selection.

## Test/Build Signals
Build signals include clean inclusion from algorithm files and core netlink/mesh code. Runtime signals are valid algorithm lookup and successful dump through generic netlink.
