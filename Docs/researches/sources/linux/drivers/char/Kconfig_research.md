# Research: sources/linux/drivers/char/Kconfig

## Purpose
This Kconfig file is the top-level menu for miscellaneous character drivers under `drivers/char`. In the listed subset it matters because it defines the `ADI` option and includes related submenus such as `agp`, `ipmi`, `hw_random`, `tpm`, and `xillybus`.

## Important APIs/data structures
- `config ADI`: build switch for `drivers/char/adi.c`.
- `source` entries for nested subsystems, including `drivers/char/agp/Kconfig`.
- Numerous other char-driver options that coexist in the same menu and influence build ordering in the parent Makefile.

## Control flow
- During Kconfig parsing this file exposes the character-device menu entries.
- Enabling `ADI` or `AGP` causes the corresponding local Makefile rules to compile `adi.o` or descend into `agp/`.

## Dependencies
- The `ADI` entry depends on `SPARC64`.
- The `AGP` submenu is sourced separately through `drivers/char/agp/Kconfig`.

## Integration points
- Connects per-driver feature symbols to `drivers/char/Makefile`.
- Provides the configuration root for the AGP and ADI files in this work item.

## Risks
- This file is broad; changes can affect many unrelated char drivers, so it is easy to introduce menu regressions outside the narrow subset.
- The `ADI` symbol appears near the end, making it easy to miss in manual review.

## Test/build signals
- Successful `menuconfig` visibility of `ADI` on `SPARC64` and `AGP` on supported architectures is the configuration-level signal.
- Downstream object compilation in `drivers/char/Makefile` is the build signal.
