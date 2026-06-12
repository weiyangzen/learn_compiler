# Research: sources/linux/drivers/clk/sunxi/Kconfig

## Purpose
This Kconfig file controls whether the legacy Allwinner SUNXI clock drivers are built, separate from the newer `CONFIG_SUNXI_CCU` subsystem.

## Important APIs/Data Structures
- `menuconfig CLK_SUNXI` enables legacy clock support on `(ARM && ARCH_SUNXI) || COMPILE_TEST`.
- `config CLK_SUNXI_CLOCKS` enables the legacy one-node-per-clock drivers used for DT backward compatibility.
- `config CLK_SUNXI_PRCM_SUN6I`, `...SUN8I`, and `...SUN9I` gate legacy PRCM clock support.

## Control Flow
- No runtime control flow exists.
- Build selection flows from `CLK_SUNXI` into the subordinate symbols and then into the `Makefile`.

## Dependencies
- Kconfig symbols `ARM`, `ARCH_SUNXI`, and `COMPILE_TEST`.

## Integration Points
- The adjacent `Makefile` keys object inclusion off these symbols.
- The help text explicitly positions these drivers as legacy compatibility for older DT layouts, while newer platforms should use `CONFIG_SUNXI_CCU`.

## Risks
- Enabling both legacy and newer clock schemes in a migration context can create confusion about which DT provider model a board should use.
- The compatibility rationale is encoded only in help text, so downstream configurations can keep legacy support enabled longer than intended.

## Test/Build Signals
- Build signal is the presence or absence of object files in `drivers/clk/sunxi/Makefile` selections.
- Runtime signal is indirect: only systems using the legacy DT clock-provider style should depend on these drivers.
