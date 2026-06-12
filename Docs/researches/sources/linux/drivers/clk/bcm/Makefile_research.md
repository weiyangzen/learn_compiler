# Research: sources/linux/drivers/clk/bcm/Makefile

## Purpose
This Makefile maps Broadcom clock-related Kconfig symbols to the object files in `drivers/clk/bcm/`. It is the build-time dispatch table for the Broadcom clock subtree.

## Important APIs/data structures
- `obj-$(CONFIG_CLK_BCM_63XX) += clk-bcm63xx.o`
- `obj-$(CONFIG_CLK_BCM_63XX_GATE) += clk-bcm63xx-gate.o`
- `obj-$(CONFIG_CLK_BCM63268_TIMER) += clk-bcm63268-timer.o`
- `obj-$(CONFIG_CLK_BCM_KONA) += clk-kona.o clk-kona-setup.o clk-bcm281xx.o clk-bcm21664.o`
- `obj-$(CONFIG_COMMON_CLK_IPROC) += clk-iproc-armpll.o clk-iproc-pll.o clk-iproc-asiu.o`
- Additional per-driver mappings for BCM2711, BCM2835, BCM53573, Cygnus, HR2, and related SoCs.

## Control flow
During kbuild evaluation, each `obj-$(CONFIG_...)` rule conditionally appends one or more objects to the build. Shared implementation objects such as `clk-iproc-armpll.o` and `clk-iproc-asiu.o` are enabled through the helper symbol `COMMON_CLK_IPROC`, while SoC wrappers and standalone providers each have their own config gate.

## Dependencies
- Kconfig symbols defined in `drivers/clk/bcm/Kconfig` and architecture Kconfig files.
- Kbuild object-list semantics.
- Source files listed in the mappings.

## Integration points
- Connects Broadcom-specific Kconfig choices to actual object compilation.
- Shows layering: SoC wrappers like `clk-cygnus.o` depend on shared iProc implementation objects, and Kona families depend on both generic Kona support objects and per-SoC descriptor files.
- Keeps BCM2835 auxiliary clocks tied to the same top-level config as the main CPRMAN driver.

## Risks
- Missing a shared helper object can leave a SoC wrapper building but unresolved at link time.
- A wrong config gate can compile the wrong set of files for a family or omit a required companion source.
- Multi-object rules, such as the Kona and iProc groups, require coordinated maintenance when sources are added or split.

## Test/build signals
- Build signal: enabling a Broadcom config symbol should produce the exact object set encoded here.
- Link signal: successful linking of SoC wrappers indirectly validates that shared helper objects were included under the right symbols.
- Negative signal: disabled configs should omit their associated objects entirely.
