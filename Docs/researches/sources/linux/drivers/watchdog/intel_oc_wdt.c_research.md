# Research: sources/linux/drivers/watchdog/intel_oc_wdt.c

## Purpose
Intel OC watchdog driver for ACPI-described systems. It controls a memory-mapped control register, supports timeout programming, ping reloads, and stop/start with status-bit cleanup.

## Important APIs/data structures
- `struct intel_oc_wdt` stores the watchdog device, control resource, and remapped control register pointer.
- `intel_oc_wdt_ops` implements start, stop, ping, and set_timeout.
- Bitfields include timeout value, lock, enable, reload, and ICC survival status bits.
- Module parameters: `heartbeat` and `nowayout`.

## Control flow
Probe allocates state, maps the platform resource, calls setup to validate the register is not locked and clear stale status bits, initializes watchdog ranges and timeout, and registers through devm. Start writes timeout and enable bits. Stop clears enable. Ping sets the reload bit. Set-timeout updates low timeout bits and the watchdog_device timeout.

## Dependencies
Depends on ACPI matching, platform MMIO resources, `devm_platform_get_and_ioremap_resource`, watchdog core, and bitfield helpers.

## Integration points
Matches ACPI HID `INTC10B0` through the platform driver `intel_oc_wdt`. Userspace interacts through watchdog core; reboot/unregister cleanup is handled by watchdog helpers.

## Risks
A locked control register prevents configuration and fails setup. Status-bit handling must not accidentally preserve stale survival flags. Timeout field is only 10 bits with 1 to 1024 second range. Hardware semantics depend on ACPI resource correctness.

## Test/build signals
Build requires ACPI/platform/watchdog support. Runtime tests should cover locked-register failure, timeout writes, reload bit pinging, start/stop state changes, and watchdog registration on ACPI-matched hardware.
