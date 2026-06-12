# Research: sources/linux/drivers/dpll/Kconfig

## Purpose
- Defines the top-level Kconfig menu for generic DPLL device support and optional DPLL reference-count tracking.
- Pulls vendor-specific DPLL driver menus, currently the `zl3073x` subtree, under the shared DPLL feature gate.

## Important APIs/Data Structures
- `config DPLL` is the silent boolean that enables the DPLL subsystem code and its build targets.
- `config DPLL_REFCNT_TRACKER` is a debug feature that depends on `DEBUG_KERNEL`, `STACKTRACE_SUPPORT`, and `DPLL`, and selects `REF_TRACKER`.
- `source "drivers/dpll/zl3073x/Kconfig"` is the integration point that includes downstream device-driver options once the DPLL menu is open.

## Control Flow
- During kernel configuration, entering the “DPLL device support” menu exposes the base `DPLL` symbol and the optional refcount tracking debug toggle.
- Enabling `DPLL_REFCNT_TRACKER` extends the subsystem with ref-tracker instrumentation used by `dpll_core.c` for get/put tracing.
- The sourced `zl3073x` Kconfig is evaluated in this menu context, so concrete DPLL hardware drivers hang off the shared subsystem option.

## Dependencies
- Depends on the kernel Kconfig system and symbol propagation.
- `DPLL_REFCNT_TRACKER` depends on debug-kernel infrastructure and stack-trace support.
- The sourced vendor Kconfig depends on the file existing at the specified path and on matching Makefile entries.

## Integration Points
- Gates compilation of `drivers/dpll/dpll_core.c`, `dpll_netlink.c`, and `dpll_nl.c` indirectly through `CONFIG_DPLL`.
- Controls whether the ref-tracker calls compiled into `dpll_core.c` are active through `CONFIG_DPLL_REFCNT_TRACKER`.
- Serves as the root menu for vendor DPLL implementations that integrate with the subsystem core.

## Risks
- Because `config DPLL` has no prompt, it is enabled only through dependent symbols elsewhere; a missing selector in a hardware-driver Kconfig can make the subsystem disappear unexpectedly.
- Debug-only refcount tracking adds observability but also changes memory and stack-trace behavior, so subsystem bugs may reproduce differently with and without it.
- Stale `source` paths would break discoverability of vendor drivers without affecting the core file syntax.

## Test/Build Signals
- Build/configuration signals are whether the DPLL menu appears, whether `DPLL_REFCNT_TRACKER` becomes visible under the documented dependencies, and whether enabling downstream DPLL drivers also pulls in `CONFIG_DPLL`.
- Runtime signal for the debug option is the advertised debugfs tree under `/sys/kernel/debug/ref_tracker/dpll_*` once the subsystem is active.
