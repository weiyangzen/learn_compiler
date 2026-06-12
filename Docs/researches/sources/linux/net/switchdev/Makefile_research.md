# Research: sources/linux/net/switchdev/Makefile

## Purpose
This Makefile wires the switchdev core implementation into the networking build. It is intentionally small because all switchdev core code in this directory is compiled from `switchdev.c`.

## Important APIs/Data Structures
The only build rule is `obj-y += switchdev.o`, which adds the switchdev object to the built-in object list for this directory.

## Control Flow
There is no runtime control flow. During kbuild traversal, the object list causes `switchdev.c` to be compiled and linked into the kernel image whenever this directory is included by the parent networking build.

## Dependencies
This Makefile depends on parent kbuild logic and the Kconfig selection that includes the switchdev directory. It does not express conditional object inclusion itself.

## Integration Points
The file integrates with `sources/linux/net/switchdev/Kconfig` and `sources/linux/net/switchdev/switchdev.c`. The resulting `switchdev.o` provides notifier registration, deferred object/attribute handling, bridge port offload notifications, and helper traversal APIs.

## Risks
Because the rule is unconditional within this directory, correctness depends on the parent Makefile only descending into `net/switchdev` when switchdev support is intended. Any future split into optional objects would need explicit `obj-$(CONFIG_...)` rules.

## Test/Build Signals
The expected build signal is a compiled `switchdev.o` when switchdev is enabled. A minimal configuration check should confirm no unresolved switchdev symbols for drivers that select or depend on switchdev.
