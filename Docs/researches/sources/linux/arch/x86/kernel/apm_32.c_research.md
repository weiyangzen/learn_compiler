# Research: sources/linux/arch/x86/kernel/apm_32.c

## Purpose
This file implements the legacy 32-bit x86 APM BIOS driver. It provides BIOS call wrappers pinned to CPU0, a kernel thread that polls APM events, suspend/standby/poweroff handling, `/proc/apm` and `/dev/apm_bios` user interfaces, and an APM-backed cpuidle path for systems that still rely on APM instead of ACPI.

## Important APIs/Data Structures
- `struct apm_user`: per-open-file state for `/dev/apm_bios`, including event queue positions, privilege bits, and pending suspend/standby acknowledgements.
- `struct apm_bios_call`: register block used by `__apm_bios_call()` and `__apm_bios_call_simple()`.
- BIOS wrappers: `apm_bios_call()`, `apm_bios_call_simple()`, `apm_get_event()`, `set_power_state()`, `set_system_power_state()`, `apm_get_power_status()`, `apm_engage_power_management()`.
- Power management entry points: `suspend()`, `standby()`, `apm_power_off()`, `apm_do_idle()`, `apm_do_busy()`.
- Userspace interfaces: `apm_bios_fops`, `apm_device`, `proc_apm_show()`.
- Thread/lifecycle functions: `apm()`, `apm_mainloop()`, `apm_event_handler()`, `apm_init()`, `apm_exit()`.
- Policy/config state: `debug`, `power_off`, `bounce_interval`, `allow_ints`, `broken_psr`, `realmode_power_off`, `idle_threshold`, `idle_period`, `smp`, and a large DMI quirk table.

## Control Flow
Module initialization begins in `apm_init()`. It applies DMI quirks, validates BIOS presence and 32-bit APM support, rejects unsupported environments such as ACPI-enabled systems or SMP without explicit opt-in, programs CPU0 GDT descriptors for the BIOS code/data segments, creates `/proc/apm`, starts the `kapmd` kernel thread, registers `/dev/apm_bios`, and optionally installs the APM cpuidle driver.

The `kapmd` thread runs `apm()`, which pins itself to CPU0, negotiates/adjusts the APM connection version, enables or engages PM if needed, optionally installs `pm_power_off`, and enters `apm_mainloop()`. That loop sleeps for `APM_CHECK_TIMEOUT`, then calls `apm_event_handler()`. `apm_event_handler()` uses `check_events()` to poll BIOS events via `apm_get_event()`, maintain bounce suppression and pending-ack counters, queue notifications to userspace clients, and invoke `standby()` or `suspend()` when conditions allow.

Suspend/standby paths combine PM core hooks (`dpm_suspend_*`, `syscore_suspend/resume`) with BIOS `set_system_power_state()` calls and then queue resume events back to listeners. Userspace can participate through `/dev/apm_bios`: `do_read()` drains queued events, `do_poll()` reports readiness, `do_ioctl()` allows privileged standby/suspend acknowledgement or requests, and `do_release()` resolves pending requests when a client exits.

BIOS execution itself is isolated in `__apm_bios_call()` and `__apm_bios_call_simple()`. Both run only on CPU0, patch in a “bad BIOS” descriptor, manage interrupts/IBT state, invoke assembly stubs, and translate carry/error code state into `call.err`.

## Dependencies
- Linux PM, cpuidle, freezer, miscdevice, procfs, seq_file, poll, DMI, capability, and scheduler APIs.
- x86-specific BIOS call assembly helpers, GDT accessors, real-mode restart support, syscore, PIT timer reinit, and processor save/restore helpers.
- Global `apm_info`/APM BIOS setup data provided by the arch x86 APM support layer.

## Integration Points
- Registers `pm_power_off = apm_power_off` when configured.
- Exposes `/dev/apm_bios` through `misc_register()` and `/proc/apm` through `proc_create_single()`.
- Hooks the display blanking path with `console_blank_hook = apm_console_blank` when enabled.
- Registers an APM-specific cpuidle driver/device when the idle threshold policy allows BIOS idle calls.
- Uses DMI callbacks to mutate runtime policy for known-bad BIOSes without changing generic APM code.

## Risks
- APM is explicitly not SMP-safe by default; calling BIOS services on the wrong CPU or with wrong interrupt state can hang firmware or corrupt execution.
- Suspend/resume depends on fragile BIOS behavior, old descriptor state, and assorted DMI workarounds. Incorrect quirks or unrecognized firmware bugs can cause hangs, bad battery status, or broken poweroff.
- User acknowledgement logic around suspend/standby counters is subtle. Queue overflow, client exit timing, or mismatched pending counts can trigger unexpected transitions.
- The cpuidle path estimates long-term idleness and may perform poorly or fail repeatedly on buggy BIOSes, which is why the file carries forbid-idle and DMI melt-down workarounds.
- This driver is legacy-only and intentionally defers to ACPI when available.

## Test/Build Signals
- Built as a loadable module or built-in x86 APM driver, ending with `module_init(apm_init)` and `module_exit(apm_exit)`.
- Boot/module-load logs validate detection, BIOS version, negotiated connection version, DMI quirk activation, and whether APM was disabled for ACPI/SMP safety.
- Runtime validation comes from working `/proc/apm`, `/dev/apm_bios`, suspend/standby/poweroff behavior, and cpuidle registration on supported systems.
- There are no unit tests; meaningful validation requires 32-bit x86 firmware or emulation that still exposes APM BIOS services.
