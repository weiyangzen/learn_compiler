# Research: sources/linux/scripts/gcc-plugins/latent_entropy_plugin.c

## Purpose
`latent_entropy_plugin.c` implements a GCC plugin that instruments functions marked `__latent_entropy` and initializes marked static variables with random constants. The goal is to mix compiler-visible program state into the kernel's `latent_entropy` variable during boot/runtime.

## Important APIs/data structures
- Attribute handler `handle_latent_entropy_attribute()` validates function/variable use and initializes integer, fixed integer array, or integer-field struct variables.
- `latent_entropy_decl` is a GGC-rooted tree for the global `latent_entropy` symbol.
- `get_random_const()` uses `-frandom-seed` deterministically when present, otherwise `/dev/urandom`.
- GIMPLE helpers create local entropy variables and assignments.
- Generated GIMPLE pass `latent_entropy` runs before `optimized`.

## Control flow
Plugin init parses the optional `disable` argument, registers the attribute, start-unit declaration setup, GGC roots, and pass. The pass gate selects non-noreturn functions with the attribute. Execution creates a local entropy variable, initializes it from frame address and global entropy, perturbs it in each basic block, then writes it back near returns or tail calls.

## Dependencies
It depends on GCC internals via `gcc-common.h`, the GIMPLE pass generator, `/dev/urandom`, and kernel source declarations/attributes around `latent_entropy`.

## Integration points
Kbuild loads the plugin when latent entropy is enabled. Kernel code uses `__attribute__((latent_entropy))` through kernel macros, and the plugin references the external volatile `latent_entropy` global.

## Risks
Instrumentation mutates CFG/GIMPLE and depends on SSA update flags. Random variable initializers affect reproducibility unless `-frandom-seed` is set. The attribute rejects initialized or non-static variables, so annotations must follow strict rules.

## Test/build signals
Signals include plugin load/version check success, accepted/rejected attribute diagnostics, GIMPLE dumps showing inserted entropy operations, and successful kernel builds with `CONFIG_GCC_PLUGIN_LATENT_ENTROPY`.
