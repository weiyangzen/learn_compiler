# Research: sources/linux/arch/m68k/include/asm/oplib.h

## Purpose
Declares OpenPROM helper interface.

## Important APIs/Data Structures
- Types: `enum prom_major_version`, `enum prom_input_device`, `enum prom_output_device`, `struct linux_prom_ranges`, `struct linux_prom_registers`
- Call surface: `prom_init`, `prom_unmapio`, `prom_devopen`, `prom_devclose`, `prom_reboot`, `prom_feval`, `prom_cmdline`, `prom_halt`, `void`, `prom_setsync`
- Constants/macros: `__SPARC_OPLIB_H`

## Control Flow
The header first pulls in `linux/compiler.h`, `asm/openprom.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `prom_init`, `prom_unmapio`, `prom_devopen`, `prom_devclose`, `prom_reboot`.

## Dependencies
- Direct includes: `linux/compiler.h`, `asm/openprom.h`
- Cross-links to other listed m68k files: `sources/linux/arch/m68k/include/asm/openprom.h`
- External linkage points referenced or exported here include `romvec`, `prom_vers`, `prom_prev`, `prom_root_node`, `prom_nodeops`, `prom_init`, `prom_getbootargs`, `prom_mapio`.

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization. Within the listed subset, the most immediate neighbors are `openprom.h`.

## Risks
Because this file is mostly declarative, regressions usually appear indirectly when downstream code compiles against wrong constants, missing declarations, or misselected configuration paths.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
