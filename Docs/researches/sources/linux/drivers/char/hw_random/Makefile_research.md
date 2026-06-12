# Research: sources/linux/drivers/char/hw_random/Makefile

## Purpose
Maps `CONFIG_HW_RANDOM*` Kconfig symbols to the object files that implement the hardware RNG core and backend drivers.

## Important APIs/data structures
- `obj-$(CONFIG_HW_RANDOM) += rng-core.o` with `rng-core-y := core.o`.
- One-line object mappings for each backend, for example `obj-$(CONFIG_HW_RANDOM_INTEL) += intel-rng.o`.
- Composite object rule `n2-rng-y := n2-drv.o n2-asm.o` for the Niagara2 driver.

## Control flow
- Kernel build logic evaluates `CONFIG_` symbols and includes the corresponding object files.
- `rng-core.o` is always the central aggregator when `CONFIG_HW_RANDOM` is enabled.
- Backend objects compile independently and link only when their symbols are selected.

## Dependencies
- Consumes Kconfig symbols from `hw_random/Kconfig`.
- Must stay consistent with actual source filenames and any multi-object drivers such as `n2-rng`.

## Integration points
- Connects the RNG subsystem to the kernel build system.
- Encodes which files become modules like `amd-rng`, `cctrng`, `jh7110-trng`, or `rng-core`.

## Risks
- Any mismatch between Kconfig symbol names and Makefile variables produces silent missing modules.
- Composite drivers require synchronized object lists; omitting a helper object breaks link-time assembly.

## Test/build signals
- Main signal is that selected `CONFIG_HW_RANDOM_*` options produce the expected `.o` and module outputs.
- Link failures or missing module artifacts are the immediate indicators of Makefile drift.
