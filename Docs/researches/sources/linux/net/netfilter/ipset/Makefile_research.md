# Research: sources/linux/net/netfilter/ipset/Makefile

## Purpose
This Makefile builds the ipset core module and selected set type modules. It ties the ipset Kconfig symbols to `ip_set_core.c`, protocol helpers, bitmap types, hash types, and list types.

## Important APIs/Data Structures
- `ip_set-y := ip_set_core.o ip_set_getport.o pfxlen.o` defines the composite core module.
- `obj-$(CONFIG_IP_SET) += ip_set.o` builds the core when ipset is enabled.
- Per-type `obj-$(CONFIG_IP_SET_...)` lines build bitmap/hash/list modules.

## Control Flow
Kbuild forms `ip_set.o` from its three core objects, then conditionally builds each selected set type object as its own module or built-in object. Header templates such as `ip_set_bitmap_gen.h` and `ip_set_hash_gen.h` are included from type source files and are not direct Makefile outputs.

## Dependencies
The Makefile relies on `ipset/Kconfig` for valid symbol combinations. `ip_set_core.o` depends on nfnetlink and Netfilter sockopt APIs; `ip_set_getport.o` supplies shared packet port extraction helpers to port-aware types.

## Integration Points
The parent Netfilter Makefile enters this directory through `obj-$(CONFIG_IP_SET) += ipset/`. Concrete modules register with the core via `ip_set_type_register()` during module init.

## Risks
If a type is configured but omitted here, userspace may request a set type that can never autoload. If `ip_set-y` drops a helper such as `ip_set_getport.o`, modules depending on exported helper symbols can fail to link or load.

## Test/Build Signals
Build `CONFIG_IP_SET=y/m` and the listed bitmap/hash types. Expected artifacts include the composite `ip_set` object and individual modules for enabled set types. Link-time undefined-symbol checks are important because many type modules depend on exports from `ip_set_core.o`.
