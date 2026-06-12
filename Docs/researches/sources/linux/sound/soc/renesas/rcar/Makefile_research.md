# Research: sources/linux/sound/soc/renesas/rcar/Makefile

## Purpose

`renesas/rcar/Makefile` selects the object files for the R-Car SRU/SCU/SSIU/SSI driver and the R-Car MSIOF audio driver.

## Important APIs/Data Structures

- `snd-soc-rcar-y` combines `core.o`, `gen.o`, `dma.o`, `adg.o`, `ssi.o`, `ssiu.o`, `src.o`, `ctu.o`, `mix.o`, `dvc.o`, `cmd.o`, and `debugfs.o`.
- `obj-$(CONFIG_SND_SOC_RCAR)` builds `snd-soc-rcar.o`.
- `snd-soc-msiof-y` contains `msiof.o`.
- `obj-$(CONFIG_SND_SOC_MSIOF)` builds `snd-soc-msiof.o`.

## Control Flow

There is no runtime control flow. Kbuild evaluates the file when the parent Renesas Makefile recurses into `rcar/`, then links composite modules according to enabled Kconfig symbols.

## Dependencies

The build depends on `CONFIG_SND_SOC_RCAR` and `CONFIG_SND_SOC_MSIOF`, which are defined in the parent Renesas Kconfig.

## Integration Points

This file is the R-Car-specific continuation of `sound/soc/renesas/Makefile` and binds R-Car Kconfig choices to their implementation objects.

## Risks

The R-Car composite driver is split across many cooperating objects; omitting one can cause missing symbols or incomplete audio graph functionality. Object order can matter for built-in initialization dependencies.

## Test/Build Signals

With `SND_SOC_RCAR=y/m`, the build should produce `snd-soc-rcar` from all listed objects. With `SND_SOC_MSIOF=y/m`, it should produce `snd-soc-msiof` from `msiof.o`.
