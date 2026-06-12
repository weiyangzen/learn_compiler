# Research: sources/linux/sound/soc/intel/Makefile

## Purpose
This Makefile routes enabled Intel ASoC configuration symbols to common, platform, DSP, and board subdirectories.

## Important APIs/Data Structures
It uses Kbuild `obj-$(CONFIG_...)` assignments for `common/`, `atom/`, `catpt/`, `keembay/`, `avs/`, and `boards/`.

## Control Flow
When `CONFIG_SND_SOC` is enabled, Kbuild descends into `common/` and `boards/`. Specific platform directories are added when their configuration symbols are enabled.

## Dependencies
It depends on the symbols declared in `intel/Kconfig` and broader ASoC symbols. Subdirectory Makefiles own the detailed object lists.

## Integration Points
This is the top-level build dispatch for Intel ASoC platform support. It connects Atom HiFi2, CATPT, Keembay, AVS, common helpers, and machine boards to the kernel build.

## Risks
Because `common/` and `boards/` are included for all `CONFIG_SND_SOC` builds, their own Makefiles and Kconfig guards must prevent inappropriate objects from compiling. Platform directory symbol drift would drop an entire driver family.

## Test/Build Signals
Build output should show subdirectory traversal matching enabled symbols, such as `atom/` for `CONFIG_SND_SST_ATOM_HIFI2_PLATFORM` and `catpt/` for `CONFIG_SND_SOC_INTEL_CATPT`.
