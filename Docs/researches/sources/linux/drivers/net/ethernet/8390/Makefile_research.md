# Research: sources/linux/drivers/net/ethernet/8390/Makefile

## Purpose

This Makefile maps 8390-family Kconfig symbols to board-driver objects and shared 8390 core variants. It is the Kbuild integration point for National Semiconductor 8390-compatible Ethernet drivers.

## Important APIs/Data Structures

- Direct board objects include `mac8390.o`, `etherh.o`, `ax88796.o`, `hydra.o`, `mcf8390.o`, `xsurf100.o`, and `zorro8390.o`.
- `CONFIG_APNE`, `CONFIG_NE2K_PCI`, `CONFIG_PCMCIA_PCNET`, and `CONFIG_STNIC` link their board objects with `8390.o`.
- `CONFIG_NE2000` links `ne.o` with `8390p.o`.
- The object lists encode which board drivers need the no-delay generic core and which need the delayed-I/O core.

## Control Flow

- Kbuild evaluates each `obj-$(CONFIG_*)` line and adds objects as built-in or modular outputs based on the Kconfig value.
- Multi-object entries such as `apne.o 8390.o` ensure the board driver and the generic core are built together for that configuration.
- There are no local composite `foo-y` aggregations; all mappings are direct object additions.

## Dependencies

- Depends on `sources/linux/drivers/net/ethernet/8390/Kconfig` to define the configuration symbols.
- Depends on the source files in the same directory, especially the shared `8390.c` and `8390p.c` core wrappers.
- Uses standard Linux Kbuild semantics for `obj-*` lists.

## Integration Points

- The parent Ethernet Makefile includes this directory as part of the kernel networking driver build.
- Module outputs follow object names; shared core objects can be linked into modules when listed beside a board object.
- This file expresses the practical integration contract between board drivers and the generic 8390 core variants.

## Risks

- Choosing `8390.o` versus `8390p.o` incorrectly can break hardware that requires delayed port I/O or unnecessarily change timing behavior.
- If a board driver uses exported `ei_*` or `eip_*` symbols but the corresponding core object is not listed, module linking will fail.
- Updating Kconfig symbols without this Makefile would make options appear but not build the intended driver.

## Test/Build Signals

- Build signal: `CONFIG_APNE=m` should build an `apne` module with the no-delay 8390 core included; `CONFIG_NE2000=m` should build `ne` with `8390p.o`.
- Link signal: no 8390-family module should have unresolved `ei_*`, `eip_*`, or `NS8390*` symbols.
- Negative build signal: disabled symbols should not add their board objects or shared core variants.
