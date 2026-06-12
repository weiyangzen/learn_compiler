# Research: sources/linux/kernel/power/Makefile

## Purpose
`kernel/power/Makefile` maps power-management Kconfig symbols to object files and per-object compiler flags for the kernel power subsystem.

## Important APIs/Data Structures
- Dynamic-debug builds add `-DDEBUG` for `swap.o`, `snapshot.o`, and `energy_model.o`.
- `KASAN_SANITIZE_snapshot.o := n` disables KASAN instrumentation for hibernation snapshot code.
- Always built: `qos.o`.
- Config-gated objects include `main.o`, `console.o`, `process.o`, `suspend.o`, `suspend_test.o`, hibernation objects, `user.o`, `autosleep.o`, `wakelock.o`, `poweroff.o`, and Energy Model objects.
- Composite object `em.o` contains `energy_model.o` and, when `CONFIG_NET=y`, `em_netlink_autogen.o` plus `em_netlink.o`.

## Control Flow
Kbuild evaluates configuration variables and appends objects to the directory build. When `CONFIG_ENERGY_MODEL=y`, the composite `em.o` is built from `energy_model.o`; network-enabled builds include generic netlink support in the same composite. Dynamic debug alters compile-time logging behavior for selected files.

## Dependencies
- Kconfig symbols defined in `kernel/power/Kconfig` and other subsystem Kconfig files.
- Kbuild composite object rules via `em-y` and `em-$(CONFIG_NET)`.
- Source files in this directory must provide symbols expected by selected configurations.

## Integration Points
- `CONFIG_PM_AUTOSLEEP` controls inclusion of `autosleep.c`.
- `CONFIG_VT_CONSOLE_SLEEP` controls inclusion of `console.c`.
- `CONFIG_ENERGY_MODEL` and `CONFIG_NET` control inclusion of energy model and netlink files.
- Hibernation, freezer, suspend, wakelock, and sysrq poweroff sources are selected here.

## Risks
- Netlink support for the Energy Model is tied to `CONFIG_NET`; callers must use stubs when networking is disabled.
- Composite `em.o` means energy-model netlink objects share the same module/built-in linkage as the core framework.
- Disabling KASAN for snapshot code is intentional but reduces sanitizer coverage in that object.

## Test/Build Signals
- Build matrices should cover `CONFIG_ENERGY_MODEL=y` with and without `CONFIG_NET`.
- Dynamic-debug builds should show `-DDEBUG` on the listed objects.
- Power configurations should confirm only the expected objects are present in built-in archives.
