# Research: sources/linux/drivers/net/ethernet/smsc/Makefile

## Purpose

`Makefile` maps SMSC Ethernet Kconfig symbols to the object files built by kbuild. It is the local build glue for the drivers configured in `sources/linux/drivers/net/ethernet/smsc/Kconfig`.

## Important APIs And Data Structures

- `obj-$(CONFIG_SMC91X) += smc91x.o` builds the SMC91x driver when selected.
- `obj-$(CONFIG_EPIC100) += epic100.o` builds the EPIC/100 PCI driver when selected.
- `obj-$(CONFIG_SMSC9420) += smsc9420.o` builds the LAN9420 PCI driver when selected.
- `obj-$(CONFIG_SMSC911X) += smsc911x.o` builds the LAN911x/LAN921x embedded Ethernet driver when selected.

## Control Flow

There is no runtime control flow. At build time, kbuild expands each `obj-$(CONFIG_...)` assignment to either built-in, module, or omitted object membership depending on the resolved Kconfig value.

## Dependencies

- Depends on the config symbols declared in the sibling `Kconfig`.
- Depends on matching source files existing in the same directory for each object target.
- Depends on the parent networking Makefile descending into this directory.

## Integration Points

- Connects Kconfig user choices to concrete compilation units.
- Module names derive from the object targets, matching the Kconfig help text for `smc91x`, `epic100`, `smsc9420`, and `smsc911x`.
- No composite object lists are defined here; each driver builds as one C translation unit.

## Risks

- A symbol/object mismatch would make a configured driver silently fail to build or build the wrong file.
- Adding a new SMSC driver requires coordinated edits to both Kconfig and this Makefile.
- Because the file is intentionally small, accidental reordering is low risk, but deleting an entry would remove that driver from all builds.

## Test/Build Signals

- Enabling each symbol as built-in or module should compile the corresponding object.
- `make M=drivers/net/ethernet/smsc` or an equivalent subtree build should prove the object mapping is intact.
- `allmodconfig` should produce the expected SMSC driver modules when dependencies are satisfied.
