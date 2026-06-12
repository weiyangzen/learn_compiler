# Research: sources/linux/arch/mips/ralink/Makefile

## Purpose
This Makefile is the build wiring for the Ralink/MediaTek MIPS platform support directory. It selects common infrastructure objects, SoC-specific objects, and optional features such as GIC, early printk, illegal-access debugging, and bootrom debugfs export.

## Important APIs/data structures
- Base objects: `prom.o of.o reset.o`
- Conditional timer/clock split based on `CONFIG_MIPS_GIC`
- SoC object selectors for `rt288x.o`, `rt305x.o`, `rt3883.o`, `mt7620.o`, `mt7621.o`
- Optional feature objects: `ill_acc.o`, `irq.o`, `irq-gic.o`, `early_printk.o`, `bootrom.o`

## Control flow
At build time, the Makefile always includes the common Ralink boot/power infrastructure, chooses legacy timer/IRQ code or GIC-backed variants depending on configuration, adds SoC-specific identification code for the selected family, and conditionally compiles debug or early-console helpers.

## Dependencies
- Kconfig symbols in `arch/mips/ralink/Kconfig`.
- Standard Kbuild recursion semantics.

## Integration points
- Connects SoC selection, interrupt model, and optional debug features to concrete source files.
- The conditional `CONFIG_MIPS_GIC` split matches the runtime distinction between older SoCs and MT7621.

## Risks
- Misalignment between Kconfig and object lists would silently drop required low-level support.
- The timer source changes with `CONFIG_MIPS_GIC`, so build configuration materially changes runtime timekeeping code.

## Test/build signals
- Compiled object sets in the build output should match the selected SoC and interrupt model.
- `bootrom.o` only appearing under `CONFIG_DEBUG_FS` is a useful build sanity check.
