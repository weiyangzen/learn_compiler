# Research: sources/linux/net/nfc/Makefile

## Purpose
`Makefile` defines how the NFC subsystem, NFC Digital stack, NCI subtree, and HCI subtree are compiled from their component objects.

## Important APIs/data structures
- `obj-$(CONFIG_NFC) += nfc.o` builds the core NFC module/object.
- `obj-$(CONFIG_NFC_NCI) += nci/` and `obj-$(CONFIG_NFC_HCI) += hci/` descend into protocol subdirectories.
- `obj-$(CONFIG_NFC_DIGITAL) += nfc_digital.o` builds the digital protocol stack.
- `nfc-objs` lists core NFC objects: `core.o`, `netlink.o`, `af_nfc.o`, raw sockets, and LLCP components.
- `nfc_digital-objs` lists `digital_core.o`, `digital_technology.o`, and `digital_dep.o`.

## Control flow
Kbuild maps selected configuration symbols to composite objects. When NFC core is enabled, all `nfc-objs` are linked into `nfc.o`; when NFC Digital is enabled, its three digital objects are linked into `nfc_digital.o`.

## Dependencies
This file depends on Kconfig symbols declared in `net/nfc/Kconfig` and subdirectory Kconfigs. Object names must match source files in the NFC tree.

## Integration points
`core.c` initializes the NFC core and calls initialization functions from objects listed in `nfc-objs`. The digital stack links exported allocation/register helpers from `digital_core.c` with technology and NFC-DEP helpers.

## Risks
Omitting an object can leave referenced symbols unresolved or silently remove protocol functionality. Adding a source file requires updating the correct composite object or subdirectory. Built-in versus module linkage must keep initialization and exit ordering valid.

## Test/build signals
Build signals include successful `nfc.o` linkage with core, netlink, socket, rawsock, and LLCP symbols, plus successful `nfc_digital.o` linkage with digital core, technology polling, and NFC-DEP exchange symbols.
