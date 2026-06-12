# Research: sources/linux/net/bluetooth/Makefile

## Purpose
The Bluetooth Makefile maps Kconfig symbols to built objects and subdirectories for the Linux Bluetooth subsystem.

## Important APIs/data structures
The central build products are `bluetooth.o` for the core subsystem and `bluetooth_6lowpan.o` for Bluetooth 6LoWPAN. `bluetooth-y` lists core objects including `af_bluetooth.o`, HCI core/event/socket/sysfs files, L2CAP, SMP, `ecdh_helper.o`, `hci_codec.o`, `eir.o`, and HCI sync/driver support.

## Control flow
Kbuild includes `bluetooth.o` when `CONFIG_BT` is set, protocol subdirectories when their symbols are set, and `bluetooth_6lowpan.o` when `CONFIG_BT_6LOWPAN` is set. Conditional object additions attach coredump, SCO, ISO, LED, Microsoft extension, AOSP extension, debugfs, and selftest code to `bluetooth.o`.

## Dependencies
This file depends on Kconfig symbols from `Kconfig` and subdirectory Kconfig files. In this subset, it connects `6lowpan.c`, `af_bluetooth.c`, `aosp.c`, `coredump.c`, `ecdh_helper.c`, `eir.c`, `hci_codec.c`, and the BNEP directory to the build.

## Integration points
It is the integration point between source files and kernel build output. `aosp.c` is present only under `CONFIG_BT_AOSPEXT`; `coredump.c` only under `CONFIG_DEV_COREDUMP`; BNEP uses its own Makefile when `CONFIG_BT_BNEP` is enabled.

## Risks
Missing object entries can leave declared APIs unresolved only in certain configurations. Conversely, conditional objects must match header stubs or exported symbols so disabled features do not create link requirements.

## Test/build signals
Kbuild should produce `bluetooth.o` with the core helper objects and add optional objects according to enabled symbols. A targeted check is that `CONFIG_BT_AOSPEXT=y` includes `aosp.o`, `CONFIG_DEV_COREDUMP=y` includes `coredump.o`, and `CONFIG_BT_6LOWPAN=m` builds `bluetooth_6lowpan.o`.
