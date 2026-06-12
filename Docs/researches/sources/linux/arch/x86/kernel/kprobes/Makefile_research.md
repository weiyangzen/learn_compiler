# Research: sources/linux/arch/x86/kernel/kprobes/Makefile

## Purpose
This Makefile selects which x86 kprobes object files are built based on kernel configuration, splitting core probe logic, jump optimization, and ftrace-based integration into separate compilation units.

## Important APIs/data structures
- `obj-$(CONFIG_KPROBES) += core.o`: always builds the base x86 kprobes implementation when kprobes are enabled.
- `obj-$(CONFIG_OPTPROBES) += opt.o`: adds optimized jump-detour support.
- `obj-$(CONFIG_KPROBES_ON_FTRACE) += ftrace.o`: adds ftrace-backed probe handling.

## Control flow
There is no runtime flow in this file. At build time, Kbuild expands the config variables and includes only the corresponding object files in the x86 kernel build. The dependency layering mirrors the implementation: `core.o` is the base, `opt.o` extends it when optprobes are enabled, and `ftrace.o` adds an alternate fast path when kprobes-on-ftrace is available.

## Dependencies
- Kbuild conditional object syntax.
- Kernel config symbols `CONFIG_KPROBES`, `CONFIG_OPTPROBES`, and `CONFIG_KPROBES_ON_FTRACE`.

## Integration points
- Determines which source files from `arch/x86/kernel/kprobes/` contribute architecture-specific probe logic.
- Encodes the feature split expected by `common.h`, where some helpers are no-ops when optprobes are disabled.

## Risks
- Misconfigured feature combinations would surface as missing symbols or disabled functionality rather than issues in this file itself.
- The file assumes `opt.o` and `ftrace.o` are additive extensions on top of `core.o`.

## Test/build signals
- Build output should include `core.o` whenever x86 kprobes are enabled.
- Enabling optprobes or kprobes-on-ftrace should pull in `opt.o` and `ftrace.o` respectively.
- Link-time symbol availability is the main validation signal.
