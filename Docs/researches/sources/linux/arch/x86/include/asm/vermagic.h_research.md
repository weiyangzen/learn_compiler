# Research: sources/linux/arch/x86/include/asm/vermagic.h

## Purpose
This header contributes the x86-specific architecture string fragment used in module version magic, primarily distinguishing 32-bit builds by configured CPU family.

## Important APIs/data structures
- `MODULE_PROC_FAMILY` is selected from many `CONFIG_M*` processor-family options such as `CONFIG_M586`, `CONFIG_M686`, `CONFIG_MPENTIUM4`, `CONFIG_MK7`, and `CONFIG_MGEODE_LX`.
- `MODULE_ARCH_VERMAGIC` resolves to `MODULE_PROC_FAMILY` on `CONFIG_X86_32` and to the empty string on non-32-bit builds.
- On `CONFIG_X86_64`, the file deliberately does not define `MODULE_PROC_FAMILY`.

## Control flow
All behavior is compile-time selection through nested preprocessor branches. Exactly one processor-family string is expected for 32-bit builds; if no known family config is enabled, the header emits `#error unknown processor family`.

## Dependencies
- The header depends entirely on Kconfig-generated `CONFIG_*` symbols.
- It is designed to be included by the broader module-versioning machinery rather than used standalone.

## Integration points
- Module build code concatenates `MODULE_ARCH_VERMAGIC` into the final version-magic string embedded in loadable modules.
- Loader-side compatibility checks depend on that string matching the running kernel configuration.

## Risks
- Missing or inconsistent CPU-family config would stop the build on 32-bit x86 because of the explicit `#error`.
- Since x86-64 contributes an empty string here, any expectation that family-level tuning appears in 64-bit vermagic would be incorrect.

## Test/build signals
- Build signal: 32-bit kernel/module builds validate that one recognized processor family is configured.
- Runtime signal: module load compatibility checks should reject binaries whose version magic does not match the kernel’s architecture string.
