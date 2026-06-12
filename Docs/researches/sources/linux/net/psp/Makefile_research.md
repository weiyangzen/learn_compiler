# Research: sources/linux/net/psp/Makefile

## Purpose

The PSP Makefile defines the composite object built when `CONFIG_INET_PSP` is enabled.

## Important APIs and Data Structures

`obj-$(CONFIG_INET_PSP) += psp.o` creates the PSP composite object. `psp-y` includes `psp_main.o`, `psp_nl.o`, `psp_sock.o`, and the generated netlink glue `psp-nl-gen.o`.

## Control Flow

There is no runtime flow in this file. Kbuild links the PSP core, handwritten netlink operations, socket association logic, and generated generic netlink family definition into one built-in object.

## Dependencies

The Makefile depends on `CONFIG_INET_PSP`. Source-level dependencies include netdevice, generic netlink, socket association code, skb extensions, and UAPI definitions for PSP.

## Integration Points

This build file ties generated YNL code to handwritten PSP implementation files. `psp-nl-gen.o` declares the generic netlink family operations, while `psp_nl.o` and `psp_sock.o` provide handlers referenced from the generated tables.

## Risks

The generated and handwritten files must stay in sync with `Documentation/netlink/specs/psp.yaml` and UAPI enum values. Omitting `psp-nl-gen.o` would leave the netlink family undefined; omitting handwritten handlers would break generated symbol references.

## Test and Build Signals

Build signals are successful `INET_PSP=y` compilation and no undefined symbols among generated and handwritten PSP objects. Runtime signals include registration of the PSP generic netlink family during `psp_main.c` initialization.
