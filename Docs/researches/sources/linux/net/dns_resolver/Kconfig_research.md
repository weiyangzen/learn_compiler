# Research: sources/linux/net/dns_resolver/Kconfig

## Purpose
This Kconfig file defines the `DNS_RESOLVER` option. It enables the kernel DNS Resolver key type used for userspace DNS upcalls and cached DNS lookup results.

## Important APIs and Data Structures
The main symbol is `config DNS_RESOLVER`, a tristate option named "DNS Resolver support". It depends on `KEYS`, which is required because the resolver is implemented as a key type and uses `request_key()` upcalls.

## Control Flow
When selected as built-in or module, this symbol causes the DNS resolver objects from the local Makefile to be compiled. The help text documents that it creates a DNS Resolver key type and uses `/sbin/dns.resolver` through `/etc/request-key.conf`.

## Dependencies
The only explicit dependency is `KEYS`. Functional runtime dependencies include a userspace request-key helper and consumers such as CIFS or AFS that call into `dns_query()`.

## Integration Points
This option is the build-time gate for `dns_key.c` and `dns_query.c`. Filesystems and network services that need kernel-initiated DNS lookup depend on this module being available or loadable.

## Risks
If `KEYS` is disabled, the resolver cannot be built. If the option is enabled but userspace request-key rules or helpers are missing, build succeeds but DNS queries fail at runtime. The help text references `/sbin/dns.resolver`; deployments need matching userspace packaging.

## Test and Build Signals
Kconfig validation is successful when `DNS_RESOLVER=y` or `m` is selectable only with `KEYS`. Build output should produce either built-in resolver code or the `dns_resolver` module.
