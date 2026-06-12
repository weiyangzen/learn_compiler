# Research: sources/linux/drivers/mfd/ab8500-sysctrl.c

## Purpose
`ab8500-sysctrl.c` is the AB8500 system-control child driver. It exposes exported sysctrl read/write helpers for AB8500 system-control banks and installs a platform power-off callback that either reboots into charging mode or requests PMIC shutdown.

## Important APIs and Data Structures
- Global `sysctrl_dev` stores the probed platform device used by exported helpers.
- Exported APIs are `ab8500_sysctrl_read()` and `ab8500_sysctrl_write()`.
- `ab8500_power_off()` is assigned to `pm_power_off` when no other handler is installed.
- `valid_bank()` restricts access to `AB8500_SYS_CTRL1_BLOCK` and `AB8500_SYS_CTRL2_BLOCK`.
- Platform binding uses `ab8500_sysctrl_driver` and OF compatible `stericsson,ab8500-sysctrl`.

## Control Flow
Probe saves the device pointer and installs `ab8500_power_off()` as the global power-off function if available. Remove clears the pointer and unregisters the power-off hook if it still points to this driver.

On power-off, the driver checks AC and USB power supplies for online charger presence. If a charger and known battery are present, it reboots with `"charging"` to enter charge-only mode. Otherwise it blocks signals, writes PMIC shutdown/reset bits through `ab8500_sysctrl_set()`, and restores the signal mask.

## Dependencies
- Built with `ab8500-core.o` under `CONFIG_AB8500_CORE`.
- Uses ABX500 exported register APIs from `abx500-core.c`.
- Depends on AB8500 register definitions and sysctrl helper declarations.
- Uses power-supply lookup/property APIs, reboot APIs, and global `pm_power_off`.

## Integration Points
- Registered at `arch_initcall(ab8500_sysctrl_init)`.
- Added as an MFD child by `ab8500-core.c` for AB8500-family variants.
- Other drivers can call the exported sysctrl read/write helpers after probe.
- Power supply names `ab8500_ac`, `ab8500_usb`, and `ab8500_btemp` are hard-coded integration points with AB8500 power drivers.

## Risks
- The global `sysctrl_dev` supports only one active device and is not protected by locking.
- Exported helpers return `-EPROBE_DEFER` until probe, so callers must handle deferred availability.
- Power-off logic depends on hard-coded power-supply names and battery technology semantics.
- Assigning `pm_power_off` is global and can conflict with other platform power-off providers.

## Test and Build Signals
- Build with `CONFIG_AB8500_CORE`; linkage also requires ABX500 core symbols.
- Probe tests should verify OF/platform match, exported helper behavior before and after probe, invalid bank rejection, and remove cleanup.
- Runtime tests should cover power-off with no charger, charger with known battery, and missing power-supply providers.
