# Research: sources/linux/arch/mips/lantiq/Kconfig

## Purpose
- Defines the Lantiq MIPS platform configuration surface: SoC-family selection, built-in DTB policy, and the optional PCI support knob for XWAY-class systems.

## Important APIs/Data Structures
- Primary Kconfig symbols are `SOC_TYPE_XWAY`, `SOC_AMAZON_SE`, `SOC_XWAY`, `SOC_FALCON`, `LANTIQ_DT_NONE`, `DT_EASY50712`, and `PCI_LANTIQ`.
- The file also encodes side-effect dependencies through `select` clauses such as `PINCTRL_XWAY`, `PINCTRL_FALCON`, `MFD_SYSCON`, `MFD_CORE`, `HAVE_PCI`, and `BUILTIN_DTB`.

## Control Flow
- When `LANTIQ` is enabled, the first choice selects the SoC family and implicitly chooses the corresponding support infrastructure.
- A second choice controls whether a fallback DTB is linked into the kernel for legacy bootloaders that do not pass a DTB pointer.
- The final `PCI_LANTIQ` symbol is only reachable when the selected SoC is XWAY and generic PCI support is present.

## Dependencies
- Depends on the enclosing `LANTIQ` architecture option and standard Kconfig dependency resolution.
- Its symbols drive object selection in the sibling Lantiq `Makefile` hierarchy and constrain later C code through `CONFIG_*` guards.

## Integration Points
- Determines whether `arch/mips/lantiq/xway/` or `arch/mips/lantiq/falcon/` platform code is compiled.
- Controls whether built-in DTB support is available for legacy boot flows and whether PCI-specific platform hooks are reachable.

## Risks
- A wrong SoC choice will compile the wrong register definitions and init paths, which is usually fatal early in boot.
- Using the wrong built-in DTB option can make a kernel appear to boot but wire incorrect peripherals, clocks, or interrupt mappings.

## Test/Build Signals
- Build-time signals are the resolved `CONFIG_SOC_*`, `CONFIG_DT_*`, and `CONFIG_PCI_LANTIQ` values.
- There are no tests in the file; validation comes from successful object selection, DTB fallback behavior, and downstream platform bring-up.
