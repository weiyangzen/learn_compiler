# Research: sources/linux/drivers/char/hw_random/Kconfig

## Purpose
Defines the configuration surface for the hardware RNG subsystem and its individual drivers. It is the feature-selection contract that decides which backends can be built and under what platform constraints.

## Important APIs/data structures
- Top-level `menuconfig HW_RANDOM` enables `rng-core`.
- Per-driver `config HW_RANDOM_*` entries encode dependencies such as `PCI`, `HAS_IOMEM`, `ARCH_*`, or `COMPILE_TEST`.
- Help text establishes module names and expected hardware scope for each backend.

## Control flow
- Kconfig evaluation first enables or disables the `HW_RANDOM` menu.
- When enabled, each backend entry participates in dependency resolution and selects whether its object is compiled as built-in, module, or omitted.
- Resulting symbols feed directly into `drivers/char/hw_random/Makefile`.

## Dependencies
- Generic Kconfig language and architecture symbols from the wider kernel configuration space.
- Mirrors source-file expectations such as PCI presence, MMIO support, or specific SoC families.

## Integration points
- Drives build inclusion for `rng-core` and all per-hardware drivers.
- Help text links module names to runtime artifacts such as `rng-core`, `intel-rng`, `amd-rng`, and `n2-rng`.
- `COMPILE_TEST` hooks widen build coverage for non-native architectures.

## Risks
- Incorrect dependency expressions can silently exclude drivers or allow impossible builds.
- This file is easy to let drift from the actual source list in `Makefile`.
- Because it is only configuration metadata, runtime capability mismatches are caught later in probe/init paths.

## Test/build signals
- Primary signal is successful `Kconfig` resolution and correct object selection in `make oldconfig/menuconfig`.
- `COMPILE_TEST` entries indicate maintainers expect cross-architecture build coverage.
- No runtime logic exists here; correctness is inferred from matching Makefile/module behavior.
