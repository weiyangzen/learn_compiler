# Research: sources/linux/net/sctp/Makefile

## Purpose

`Makefile` maps SCTP Kconfig symbols to the SCTP core object, diagnostic module, and optional support objects.

## Important APIs/Data Structures

- `obj-$(CONFIG_IP_SCTP) += sctp.o` builds the core SCTP object.
- `obj-$(CONFIG_INET_SCTP_DIAG) += sctp_diag.o` builds SCTP inet-diag support.
- `sctp-y` lists mandatory SCTP implementation objects, including state machine, endpoint, association, transport, chunk, socket, output/input, stream scheduling, auth, and interleaving code.
- `sctp_diag-y := diag.o` maps the diagnostic module to `diag.o`.
- Conditional additions include `objcnt.o`, `proc.o`, `sysctl.o`, and `ipv6.o`.

## Control Flow

Kbuild includes the file when descending into `net/sctp`. If SCTP is enabled, it links the fixed `sctp-y` object list into `sctp.o`. Additional objects are appended according to debug object count, procfs, sysctl, and IPv6 configuration. If inet-diag support is enabled, it builds `sctp_diag.o` from `diag.o`.

## Dependencies

The file depends on `CONFIG_IP_SCTP`, `CONFIG_INET_SCTP_DIAG`, `CONFIG_SCTP_DBG_OBJCNT`, `CONFIG_PROC_FS`, `CONFIG_SYSCTL`, and `CONFIG_IPV6`. The IPv6 conditional uses `$(subst m,y,$(CONFIG_IPV6))` so IPv6 support is linked into SCTP when IPv6 is built-in or modular in a way SCTP can use.

## Integration Points

This is the build integration point for the SCTP source files in this group: `endpointola.o`, `associola.o`, `chunk.o`, `bind_addr.o`, `debug.o`, and `auth.o` are part of the core `sctp.o`; `diag.o` is part of `sctp_diag.o`.

## Risks

Removing a mandatory object from `sctp-y` can cause unresolved symbols across the tightly coupled SCTP state machine. Moving `diag.o` into the core object would change module boundaries and inet-diag dependencies. Conditional proc/sysctl/IPv6/debug objects must match the symbols used by source files.

## Test/Build Signals

Build signals are visible in Kbuild output: SCTP builds `sctp.o` only when `CONFIG_IP_SCTP` is enabled, `sctp_diag.o` only when `CONFIG_INET_SCTP_DIAG` is enabled, and optional objects appear only under their corresponding symbols. Link success is the primary signal because SCTP objects reference many cross-file helpers.
