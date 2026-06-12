# Research: sources/linux/arch/arc/plat-axs10x/Kconfig

## Purpose
This Kconfig file exposes support for Synopsys ARC AXS10x software development platforms and selects the platform-specific daughter-card variant for ARC700 (`AXS101`) or ARCv2/HS (`AXS103`) systems.

## Important APIs/data structures
- `menuconfig ARC_PLAT_AXS10X` is the main platform enable switch.
- `config AXS101` and `config AXS103` refine the selected CPU-card variant.
- Key selections include `DW_APB_ICTL`, `GPIO_DWAPB`, `HAVE_PCI`, `GENERIC_IRQ_CHIP`, and `GPIOLIB`.

## Control flow
- Enabling `ARC_PLAT_AXS10X` pulls in common platform dependencies and auto-selects one variant based on ISA family.
- The nested `if ARC_PLAT_AXS10X` gate exposes per-board prompts and help text.
- `AXS101` is only valid for `ISA_ARCOMPACT`; `AXS103` is only valid for `ISA_ARCV2`.

## Dependencies
- Depends on ARC ISA family symbols defined elsewhere in the architecture Kconfig tree.
- Feeds the platform object selection in the accompanying Makefile and enables drivers referenced by the board code.

## Integration points
- Controls whether `axs10x.o` is built.
- Documents the expected device tree pairings (`axs101.dts` or `axs103.dts`), which is important because the board code binds by DT compatible strings.

## Risks
- Selecting the wrong daughter-card symbol for the actual device tree would produce mismatched early-init behavior.
- The platform selects infrastructure like GPIO and interrupt controllers implicitly, so config changes here affect a broader driver surface.

## Test/build signals
- Successful configuration exposes the platform in menuconfig and causes the platform object to build.
- The help text itself is a useful validation hint because it ties each config to a specific DTS choice.
