# Research: sources/linux/drivers/clk/tenstorrent/Kconfig

## Purpose
This Kconfig fragment exposes the Tenstorrent Atlantis PRCM clock controller driver as a configurable kernel option.

## Important APIs/Data Structures
- Defines `CONFIG_TENSTORRENT_ATLANTIS_PRCM` as a `tristate`.
- Declares dependencies on `ARCH_TENSTORRENT || COMPILE_TEST`.
- Selects `REGMAP_MMIO`, `AUXILIARY_BUS`, and `MFD_SYSCON`, which are required by the implementation in `atlantis-prcm.c`.

## Control Flow
There is no runtime control flow. The file participates in kernel configuration:
1. The option becomes visible when the architecture or `COMPILE_TEST` permits it.
2. If enabled, Kbuild compiles the matching object from the local `Makefile`.
3. The selected helper subsystems become available automatically.

## Dependencies
- Kconfig infrastructure.
- Implied runtime dependency chain to the regmap, auxiliary bus, and syscon subsystems.

## Integration Points
- Ties directly to `drivers/clk/tenstorrent/Makefile`.
- Serves as the entry point for bringing `atlantis-prcm.c` into the kernel or module build.
- `COMPILE_TEST` support makes it usable as a cross-architecture build-health target even without Tenstorrent hardware.

## Risks
- `select MFD_SYSCON` and `select AUXILIARY_BUS` mean build dependencies are forced on, which is fine for this small subtree but broadens the config impact.
- The help text promises multiple Atlantis clock domains; if the implementation only covers a subset, users may assume more support than currently exists.

## Test/Build Signals
- Primary signal is successful `Kconfig` resolution and compilation under native `ARCH_TENSTORRENT` and `COMPILE_TEST`.
- No runtime tests are defined here.
- Because it is `tristate`, both built-in and module builds are expected to work.
