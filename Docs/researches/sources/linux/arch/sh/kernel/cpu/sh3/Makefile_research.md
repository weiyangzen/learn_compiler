# Research: sources/linux/arch/sh/kernel/cpu/sh3/Makefile

## Purpose
This makefile defines which SH-3 backend objects are built for each CPU subtype and feature combination. It is the composition layer that selects common exception code, per-subtype setup files, clock code, serial pin helpers, optional hibernation support, and optional pinmux support.

## Important APIs/data structures
- `obj-y := ex.o probe.o entry.o setup-sh3.o`: unconditional SH-3 core backend objects.
- `obj-$(CONFIG_HIBERNATION) += swsusp.o`: optional suspend/resume assembly support.
- `obj-$(CONFIG_CPU_SUBTYPE_...) += setup-... serial-...`: per-CPU platform setup and serial-pin wiring selections.
- `clock-$(CONFIG_...) := ...` and `pinmux-$(CONFIG_...) := ...`: Kconfig-driven object indirection for clock and pinmux backends.

## Control flow
- Kbuild evaluates the configuration symbols and appends the matching object files into the SH-3 backend build.
- Generic SH-3 code is always built, while subtype-specific setup/clock/pinmux files are selected by the active CPU subtype.
- The final `obj-y += $(clock-y)` and `obj-$(CONFIG_GPIOLIB) += $(pinmux-y)` lines inject the selected backend variants into the link.

## Dependencies
- Depends on Kbuild semantics and the SH architecture Kconfig symbols.
- Assumes the named setup, serial, clock, pinmux, and suspend source files exist and export the expected symbols.
- Optional pinmux objects depend on `CONFIG_GPIOLIB` being set.

## Integration points
- Directly controls whether files like `entry.S`, `probe.c`, `setup-sh770x.c`, or `clock-sh7712.c` become part of the kernel image.
- Couples CPU subtype Kconfig selections to the correct serial pin helper and clock parser implementation.
- Influences link-time availability of `arch_init_clk_ops()`, `plat_irq_setup()`, and suspend assembly entry points.

## Risks
- Wrong Kconfig-to-object mapping would compile the wrong backend and can produce subtle runtime failures rather than obvious build errors.
- Shared setup files across multiple subtypes mean a change to one object can affect several CPUs.
- There is no validation here that the chosen subtype-specific clock file matches the setup file beyond naming conventions.

## Test/build signals
- Primary signal is successful Kbuild resolution for each supported SH-3 subtype configuration.
- Link or duplicate-symbol failures would surface mapping mistakes quickly.
- Runtime validation requires booting subtype-specific images and confirming clocks, serial, IRQ, and optional hibernation all behave as expected.

