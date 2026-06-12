# Research: sources/linux/drivers/watchdog/lenovo_se30_wdt.c

## Purpose
Watchdog driver for Lenovo SE30 systems based on a Nuvoton NCT6692-style shared-memory host interface. It discovers the shared-memory window through Super-I/O and exposes watchdog core operations.

## Important APIs/data structures
- `struct lenovo_se30_wdt` stores the remapped shared-memory base, register descriptors, and watchdog_device.
- `struct nct6692_reg` identifies module, command, selector, and data index for shared-window operations.
- Helpers `read_shm_win()` and `write_shm_win()` synchronize with the EC using an ID byte and control bits.
- DMI table creates the platform device on supported Lenovo SE30 systems.

## Control flow
Probe enters Super-I/O mode, verifies chip ID masked against `0x0110`, selects the shared-memory logical device, reads its base physical address, maps the window, initializes watchdog register descriptors and limits, applies module timeout/nowayout, and registers. Start writes reset configuration then watchdog count. Stop writes count zero. Ping disables the watchdog, writes a fresh count, then re-enables because the device cannot refresh the timer register while active. Get-timeleft reads the count register.

## Dependencies
Depends on DMI, Super-I/O port access, MMIO mapping of the shared-memory window, platform devices, and watchdog core.

## Integration points
DMI matching controls platform-device creation. The watchdog core exposes userspace operations while EC/NCT6692 shared-memory protocol performs actual control.

## Risks
Shared-window readiness is bounded by polling `SHM_WIN_ID_OFFSET`; timeouts return operation failures. Ping temporarily disables the watchdog, creating a small race window. Physical base discovery depends on Super-I/O registers and correct mapping size. DMI matching must prevent accidental probing on other NCT6692 systems.

## Test/build signals
Build with DMI, I/O, MMIO, and watchdog support. Runtime tests should confirm chip detection, shared-window read/write synchronization, start/stop/ping/timeleft behavior, and DMI-gated device creation.
