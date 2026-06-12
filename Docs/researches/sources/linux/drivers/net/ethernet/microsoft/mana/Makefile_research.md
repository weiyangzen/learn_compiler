# Research: sources/linux/drivers/net/ethernet/microsoft/mana/Makefile

## Purpose
This makefile defines the object composition of the Microsoft Azure Network Adapter driver.

## Important APIs/data structures
`obj-$(CONFIG_MICROSOFT_MANA) += mana.o` declares the aggregate driver object. `mana-objs` lists the constituent objects: `gdma_main.o`, `shm_channel.o`, `hw_channel.o`, `mana_en.o`, `mana_ethtool.o`, and `mana_bpf.o`.

## Control flow
Kbuild links the listed objects into `mana.o` when `CONFIG_MICROSOFT_MANA` is enabled. If the symbol is `m`, the result is the `mana` kernel module named by the Kconfig help text.

## Dependencies
The object list depends on the GDMA core, shared-memory channel, hardware channel, Ethernet data path, ethtool support, and BPF/XDP support compiling as a single driver unit. The files in this work item cover `gdma_main.o`, `hw_channel.o`, and `mana_bpf.o`; the remaining objects are part of the same link unit but are outside this source-limited research set.

## Integration points
This file is the final build integration point for the MANA driver. It ensures exported or non-static functions can be resolved across the driver objects at link time and that module metadata in `gdma_main.o` applies to the aggregate module.

## Risks
Object ordering can matter for init/exit metadata and link resolution. Removing one listed object can produce unresolved symbols or remove features such as XDP support. Adding a source file without updating `mana-objs` leaves code unbuilt.

## Test/build signals
The key signal is a successful `mana.o` build for built-in and module configurations. Link failures would expose missing cross-object symbols among GDMA, HWC, Ethernet, ethtool, and BPF support.
