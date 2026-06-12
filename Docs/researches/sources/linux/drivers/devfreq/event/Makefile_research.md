# Research: sources/linux/drivers/devfreq/event/Makefile

## Purpose
This Makefile maps the devfreq event Kconfig symbols to the concrete object files that implement SoC event providers.

## Important APIs/data structures
- Conditional object assignments:
  - `obj-$(CONFIG_DEVFREQ_EVENT_EXYNOS_NOCP) += exynos-nocp.o`
  - `obj-$(CONFIG_DEVFREQ_EVENT_EXYNOS_PPMU) += exynos-ppmu.o`
  - `obj-$(CONFIG_DEVFREQ_EVENT_ROCKCHIP_DFI) += rockchip-dfi.o`

## Control flow
- Kbuild evaluates each `CONFIG_*` variable.
- If a symbol is `y`, the object is linked into the built-in kernel.
- If a symbol is `m`, the object is built as part of a module.
- If unset, the object is omitted.

## Dependencies
- Depends directly on the symbols defined in `drivers/devfreq/event/Kconfig`.
- Participates in the normal kernel Kbuild recursion for `drivers/devfreq/event`.

## Integration points
- This file is the build bridge between configuration and implementation.
- It determines whether the event provider sources can ever register the runtime devices consumed by devfreq clients.

## Risks
- There is no aggregation object or ordering logic here, so correctness depends entirely on Kconfig and each source file’s own module/platform registration.
- Missing entries would silently orphan a configured source file from the build.

## Test/build signals
- Successful compilation should produce the expected `.o` or module outputs for the enabled providers.
- The one-line mapping per provider makes mismatches between Kconfig and compiled artifacts straightforward to audit.
