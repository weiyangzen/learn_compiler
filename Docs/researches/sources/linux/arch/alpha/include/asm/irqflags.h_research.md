# Research: sources/linux/arch/alpha/include/asm/irqflags.h

## Purpose
This header implements Alpha local interrupt masking/unmasking primitives in terms of processor IPL (interrupt priority level) manipulation.

## Important APIs/data structures
- IPL constants `IPL_MIN` through `IPL_MAX`, plus `__min_ipl` override for broken-mask platforms.
- Helpers/macros: `getipl()`, `setipl(ipl)`, `arch_local_save_flags()`, `arch_local_irq_disable()`, `arch_local_irq_save()`, `arch_local_irq_enable()`, `arch_local_irq_restore()`, `arch_irqs_disabled_flags()`, `arch_irqs_disabled()`.

## Control flow
The helpers read or swap processor status via PAL-backed instructions (`rdps`, `swpipl`). Disable/save raise IPL to `IPL_MAX` and use compiler barriers; enable restores `IPL_MIN`; restore writes back the saved flags/level. The disabled predicates compare the observed IPL against `IPL_MAX`.

## Dependencies
- `asm/pal.h` for Alpha privileged instructions.
- Barrier helpers from the core kernel environment.

## Integration points
- Forms the architecture backend for generic `local_irq_*` APIs on Alpha.
- Used by low-level I/O/HAE paths such as `__set_hae()` in `asm/io.h`.

## Risks
- Platforms with `CONFIG_ALPHA_BROKEN_IRQ_MASK` alter the minimum IPL semantics, so callers must not hard-code assumptions.
- Correct ordering depends on the carefully placed compiler barriers around IPL changes.

## Test/build signals
- Build signal is successful IRQ core compilation.
- Runtime signals include correct interrupt masking behavior, especially around low-level critical sections.
