# Research: sources/linux/include/linux/soc/renesas/rcar-rst.h

## Purpose
Declares Renesas R-Car reset-controller helpers for reading mode pins and setting a remote-processor boot address.

## Important APIs/Data Structures
`rcar_rst_read_mode_pins(u32 *mode)` returns hardware boot mode strap state. `rcar_rst_set_rproc_boot_addr(u64 boot_addr)` programs a boot address for remote processors. Disabled builds return `-ENODEV`.

## Control Flow
Platform code reads mode pins during initialization or quirk selection, and remoteproc code sets boot address before releasing a remote processor from reset.

## Dependencies
Depends on `CONFIG_RST_RCAR`, fixed-width types, and the R-Car reset-controller implementation.

## Integration Points
R-Car board setup, clock/reset, and remoteproc drivers use this shared reset-controller service.

## Risks
Boot mode interpretation is board/SoC-specific. Programming an incorrect remote boot address can prevent firmware startup or execute wrong memory.

## Test/Build Signals
Build signals include R-Car reset enabled/disabled configs. Runtime signals include mode pin values matching board straps and remote processors booting from the programmed address.
