# Research: sources/linux/drivers/char/agp/Kconfig

## Purpose
This Kconfig file defines the AGP/`agpgart` configuration menu and the per-chipset switches that select the chipset-specific GART drivers in this subset.

## Important APIs/data structures
- `menuconfig AGP`: top-level AGP support switch producing the `agpgart` core.
- Per-chipset symbols:
  - `AGP_ALI`
  - `AGP_ATI`
  - `AGP_AMD`
  - `AGP_AMD64`
  - `AGP_ALPHA_CORE`
  - `AGP_EFFICEON`
- `INTEL_GTT`: helper symbol selected by Intel support.

## Control flow
- Enabling `AGP` exposes the submenu and allows the local Makefile to build the core backend.
- Enabling chipset symbols adds the corresponding PCI/platform driver objects from `drivers/char/agp/Makefile`.

## Dependencies
- `AGP` depends on architecture support (`ALPHA || PARISC || PPC || X86`) and `PCI`.
- Sub-options narrow further, for example `AGP_AMD64` depends on `AMD_NB`, while `AGP_ALI`, `AGP_ATI`, `AGP_AMD`, and `AGP_EFFICEON` are limited to `X86_32`.

## Integration points
- This file is the configuration root for all AGP files in the work item.
- Its symbols map directly to object rules in `drivers/char/agp/Makefile`.

## Risks
- Many options describe very old hardware; configuration help text is effectively the main documentation, so mistakes here would make niche platforms harder to support.
- The top-level menu mixes core and chipset options, so symbol dependencies need to stay coherent with actual code assumptions about architecture and PCI features.

## Test/build signals
- The primary signal is that `menuconfig` exposes only architecture-appropriate chipset options.
- Successful build of `agpgart.o` plus selected chipset drivers validates the Kconfig-to-Makefile wiring.
