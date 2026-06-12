# Research: sources/linux/scripts/Makefile.kstack_erase

## Purpose
`Makefile.kstack_erase` configures stack erasure/stack depth tracking flags for GCC plugin or Clang sanitizer-coverage implementations.

## Important APIs/data structures
It exports `KSTACK_ERASE_CFLAGS` and `DISABLE_KSTACK_ERASE`, and appends enabled flags to `KBUILD_CFLAGS`.

## Control flow
The file selects GCC stackleak plugin flags when `CONFIG_GCC_PLUGIN_STACKLEAK` is enabled, or Clang stack-depth sanitizer coverage flags when building with Clang. It also records per-file disable flags.

## Dependencies
It depends on the GCC stackleak plugin or Clang support for `-fsanitize-coverage=stack-depth`, configuration thresholds, and `SRCARCH`.

## Integration points
Kernel compile rules inherit the flags globally, and low-level files can use the exported disable flag.

## Risks
Mixing global stack instrumentation with sensitive entry/low-level code requires opt-out support. Plugin path availability is a build-time failure point.

## Test/build signals
Compile commands should include either stackleak plugin arguments or Clang stack-depth flags according to configuration.
