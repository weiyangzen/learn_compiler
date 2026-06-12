# Research: sources/linux/drivers/fwctl/Kconfig

## Purpose
- Defines the fwctl firmware-access framework and vendor provider configuration symbols.
- Documents fwctl as a restricted userspace API for firmware communication that does not fit existing subsystems.

## Important APIs/Data Structures
- `FWCTL` is the menuconfig symbol controlling the core framework.
- `FWCTL_BNXT`, `FWCTL_MLX5`, and `FWCTL_PDS` gate Broadcom bnxt, NVIDIA mlx5, and AMD/Pensando pds providers.
- Dependencies tie providers to their owning base drivers: `BNXT`, `MLX5_CORE`, and `PDS_CORE`.

## Control Flow
- At configuration time, enabling `FWCTL` exposes provider choices.
- Provider symbols become selectable only when their underlying device drivers are enabled.
- There is no runtime control flow in this file; it feeds kbuild symbol selection.

## Dependencies
- Depends on matching provider driver symbols and the fwctl core implementation.
- Assumes the Makefile maps each Kconfig symbol to the correct directory or object.

## Integration Points
- Connects fwctl support into the kernel configuration UI.
- Controls whether vendor auxiliary drivers can register `struct fwctl_device` instances.

## Risks
- Missing or weak dependencies could create build configurations where a provider compiles without its vendor API surface.
- Help text describes powerful debug/configuration access, so downstream configuration policy matters for lockdown-sensitive systems.

## Test/Build Signals
- `menuconfig` visibility and successful builds for `FWCTL=y/m` with each provider are the primary signals.
- Link failures in provider modules usually indicate Kconfig dependency drift.
