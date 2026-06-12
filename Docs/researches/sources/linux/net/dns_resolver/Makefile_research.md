# Research: sources/linux/net/dns_resolver/Makefile

## Purpose
This Makefile wires the DNS Resolver implementation into the kernel build.

## Important APIs and Data Structures
The build target is `dns_resolver.o`, gated by `obj-$(CONFIG_DNS_RESOLVER)`. Its composite object list is `dns_resolver-y := dns_key.o dns_query.o`.

## Control Flow
When `CONFIG_DNS_RESOLVER` is enabled, Kbuild links `dns_key.o` and `dns_query.o` into `dns_resolver.o`. Depending on whether the symbol is built-in or modular, that object is linked into vmlinux or emitted as the `dns_resolver` module.

## Dependencies
The Makefile depends on the Kconfig symbol from the same directory. Source dependencies are the two local implementation files.

## Integration Points
The composite object exposes the DNS key type registration from `dns_key.c` and the exported `dns_query()` helper from `dns_query.c` as one resolver module.

## Risks
Adding resolver sources requires updating `dns_resolver-y`; otherwise files compile nowhere. Removing either listed file breaks the composite module because `dns_query.c` depends on globals and key type declarations from `dns_key.c`.

## Test and Build Signals
Build signals are Kbuild producing `dns_key.o`, `dns_query.o`, and `dns_resolver.o` when `CONFIG_DNS_RESOLVER` is enabled. Module builds should emit `dns_resolver.ko`.
