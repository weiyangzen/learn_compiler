# Research: sources/linux/drivers/clk/mvebu/Makefile

## Purpose
- Maps MVEBU clock Kconfig symbols to the object files that implement shared helpers and SoC-specific clock drivers.

## Important APIs/Data Structures
- Shared objects: `common.o`, `clk-cpu.o`, `clk-corediv.o`, and `armada_ap_cp_helper.o`.
- SoC objects: Armada 370/375/38x/39x/37xx/XP, AP806/AP CPU/CP110 system controllers, Dove, Kirkwood, and Orion.

## Control Flow
- Build-time only: each `obj-$(CONFIG_...)` line determines whether an object is compiled into the kernel image.

## Dependencies
- Consumes the configuration symbols declared in `sources/linux/drivers/clk/mvebu/Kconfig`.

## Integration Points
- Defines how the MVEBU subtree plugs into kbuild and which helper layers are shared across SoCs.

## Risks
- Object composition is straightforward; the only subtlety is that some SoCs pull multiple objects, such as Armada 37xx and Armada XP.

## Test/Build Signals
- Build signal: the mapping shows which features are split across multiple translation units and which are monolithic.
