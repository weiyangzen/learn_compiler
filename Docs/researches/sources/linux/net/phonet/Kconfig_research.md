# Research: sources/linux/net/phonet/Kconfig

## Purpose

`Kconfig` defines the `PHONET` configuration symbol for the Nokia Phone Network protocol family. It controls whether the Phonet protocol stack and pipe endpoint support are built into the kernel, built as modules, or omitted.

## Important APIs and Data Structures

The only symbol is `config PHONET`, a tristate option named "Phonet protocols family". Its help text describes Phonet as a packet-oriented protocol used with Nokia modems, Maemo cellular data connectivity, and Nokia phone control.

## Control Flow

Kconfig selection has no runtime flow. At build configuration time, setting `PHONET=y` or `PHONET=m` enables the Makefile entries for `phonet.o` and `pn_pep.o`. Leaving it disabled prevents the Phonet socket family, route/address netlink handlers, sysctl, datagram protocol, and pipe endpoint module from being built.

## Dependencies

This option declares no explicit dependencies in the file. The corresponding source files depend on core networking, sockets, netdevice, rtnetlink, procfs, and sysctl infrastructure, so normal networking configuration is implicitly required by the surrounding kernel build.

## Integration Points

The symbol is consumed by `sources/linux/net/phonet/Makefile`. When enabled, the resulting modules register `PF_PHONET`, `ETH_P_PHONET` packet handling, rtnetlink handlers for Phonet addresses/routes, `/proc/net/phonet`, `/proc/net/pnresource`, and optional pipe/GPRS behavior.

## Risks

Because `PHONET` is tristate, code must work both built-in and modular. Init/exit ordering matters: protocol registration, netdevice notifiers, per-net state, and rtnetlink handlers must unwind cleanly if later init steps fail. The help text says "If unsure, say N", reflecting niche hardware and a smaller test surface than mainstream networking.

## Test and Build Signals

Build validation should cover `PHONET=n`, `PHONET=m`, and `PHONET=y`. Runtime validation for enabled builds should confirm module load/unload, creation of `AF_PHONET` datagram and seqpacket sockets, Phonet address/route netlink operations, sysctl registration, and no missing symbol issues between `phonet.o` and `pn_pep.o`.
