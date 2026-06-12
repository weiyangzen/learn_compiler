# Research: sources/linux/drivers/watchdog/sp5100_tco.c

## Purpose
This driver supports AMD/ATI/Hygon SP5100, SB800, and embedded FCH TCO watchdog timers. It discovers a matching SMBus PCI device, creates a platform device, maps the watchdog MMIO window, configures decode and resolution bits, and exposes the TCO timer through the watchdog framework.

## Important APIs/data structures
`enum tco_reg_layout` distinguishes `sp5100`, `sb800`, `efch`, and `efch_mmio` access paths. `struct sp5100_tco` stores the watchdog device, mapped base, and layout. Main callbacks are `tco_timer_start()`, `tco_timer_stop()`, `tco_timer_ping()`, `tco_timer_set_timeout()`, and `tco_timer_get_timeleft()`. Setup helpers handle PM I/O, PCI config, and EFCH MMIO discovery.

## Control flow
Module init scans PCI devices against `sp5100_tco_pci_tbl`, registers a platform driver, and registers a synthetic platform device. Probe picks a register layout, initializes watchdog bounds and policy, calls `sp5100_tco_setupdevice()`, and registers the device. Setup reserves PM I/O or EFCH PM MMIO, determines primary and alternate watchdog MMIO addresses, maps the region, enables decode/resolution, initializes action and bootstatus, sets the initial heartbeat, and stops the timer before registration.

## Dependencies
The driver depends on PCI enumeration/config access, platform devices, port and MMIO resource management, watchdog core, and constants from `sp5100_tco.h`.

## Integration points
It deliberately does not register a PCI driver even though it exports a PCI ID table; another driver may own the same SMBus PCI function. The synthetic platform driver is named `sp5100-tco`, and watchdog integration uses devm registration plus stop-on-reboot/unregister.

## Risks
Address discovery has multiple chipset-specific branches and can fail if firmware did not enable decode or if MMIO regions are busy. `action` toggles reset/poweroff behavior and must match platform expectations. The global `sp5100_tco_pci` means only one matching chipset is supported.

## Test/build signals
Build requires the header constants and PCI IDs. Runtime validation should cover each layout branch, PM I/O reservation failures, EFCH MMIO reservation and mapping, alternate MMIO fallback, `SP5100_WDT_DISABLED`, bootstatus detection, action bit programming, and watchdog start/stop/ping/timeleft.
