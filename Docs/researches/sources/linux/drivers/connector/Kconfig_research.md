# Research: sources/linux/drivers/connector/Kconfig

## Purpose
This Kconfig file declares the kernel Connector subsystem and the optional process-events producer built on top of it. It controls whether generic userspace-to-kernel connector support and `/proc` process event reporting are available in a kernel build.

## Important APIs/data structures
- `menuconfig CONNECTOR` is the top-level tristate for the connector subsystem.
- `config PROC_EVENTS` is the optional boolean for process event reporting.
- `depends on NET` ties connector availability to the net subsystem.
- `depends on CONNECTOR=y` for `PROC_EVENTS` forces process events to be built in only when connector itself is built in, not modular.

## Control flow
Kconfig evaluation exposes `CONNECTOR` first. If enabled, the nested `if CONNECTOR` block reveals `PROC_EVENTS`. The selected values then control object inclusion in `drivers/connector/Makefile`.

## Dependencies
- Depends on the kernel Kconfig system and the broader networking stack symbol `NET`.
- Couples directly to the connector Makefile and implementation files in this directory.

## Integration points
- `CONNECTOR` governs build of the generic `cn` connector core.
- `PROC_EVENTS` governs build of `cn_proc.c`, the process-events connector producer.

## Risks
- The `CONNECTOR=y` requirement for `PROC_EVENTS` is strict: users expecting process events with a modular `cn` build will not get that configuration.
- Help text is high-level; misuse is more likely if downstream integrators do not notice the built-in-only dependency.

## Test/build signals
- Build signal: toggling `CONNECTOR` and `PROC_EVENTS` changes which objects the connector Makefile emits.
- Configuration signal: `menuconfig` visibility itself reflects whether `NET` is enabled.
