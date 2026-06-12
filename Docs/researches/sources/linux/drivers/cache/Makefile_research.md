# Research: sources/linux/drivers/cache/Makefile

## Purpose
This Makefile maps cache-maintenance Kconfig symbols to the object files built in `drivers/cache`, defining which controller backends become part of the kernel or modules.

## Important APIs/Data Structures
- Build mappings:
  - `CONFIG_AX45MP_L2_CACHE -> ax45mp_cache.o`
  - `CONFIG_SIFIVE_CCACHE -> sifive_ccache.o`
  - `CONFIG_STARFIVE_STARLINK_CACHE -> starfive_starlink_cache.o`
  - `CONFIG_HISI_SOC_HHA -> hisi_soc_hha.o`

## Control Flow
There is no runtime flow. Kbuild evaluates each `obj-$(CONFIG_...)` assignment and includes the corresponding object in the final build when the symbol is `y` or builds it as a module when the symbol is `m` for tristate entries.

## Dependencies
- Directly depends on the symbol definitions in `drivers/cache/Kconfig`.
- Indirectly depends on each object source file and their architecture/framework prerequisites.

## Integration Points
- This file is the bridge between configuration policy and actual compilation for the cache-maintenance subsystem.
- Module naming behavior for `hisi_soc_hha` follows from the Kconfig tristate plus this object mapping.

## Risks
- A wrong object mapping or stale config symbol would prevent a backend from building even if Kconfig exposes it.
- Because the file is tiny, accidental edits can have outsized impact on subsystem coverage.

## Test/Build Signals
- Build signal: successful `make` should emit the expected cache objects or modules according to the chosen config.
- Audit signal: the file currently covers only four backends, so unexpected missing objects usually indicate a Kconfig/Makefile mismatch quickly.
