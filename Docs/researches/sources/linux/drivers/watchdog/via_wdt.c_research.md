# Research: sources/linux/drivers/watchdog/via_wdt.c

## Purpose
This PCI driver supports watchdog timers in VIA chipsets. It allocates/configures an MMIO watchdog window via PCI config space, uses an internal kernel timer to refresh the short hardware heartbeat, and exposes a longer user-space watchdog timeout through watchdog core.

## Important APIs/data structures
Global state includes `wdt_dev`, `wdt_res`, `wdt_mem`, `mmio`, `timer`, and `next_heartbeat`. Register helpers use `VIA_WDT_CTL` and `VIA_WDT_COUNT`. Watchdog callbacks are `wdt_start()`, `wdt_stop()`, `wdt_ping()`, and `wdt_set_timeout()`, with `wdt_timer_tick()` performing internal refreshes.

## Control flow
PCI probe enables the device, allocates a small MMIO resource, writes it into PCI config, enables watchdog MMIO decode, reserves and maps the region, initializes timeout and bootstatus, registers the watchdog, and starts the internal refresh timer in case BIOS already enabled hardware. Start writes count/control bits, schedules refresh, and records the user heartbeat deadline. Timer ticks keep resetting hardware while user space is on time or the watchdog is inactive; otherwise it stops pinging and lets hardware reboot.

## Dependencies
The driver depends on PCI device matching/configuration, global resource allocation, MMIO mapping, jiffies timers, and watchdog core.

## Integration points
It binds to VIA CX700, VX800, and VX855 PCI IDs through `module_pci_driver()`. Watchdog core exposes the user ABI, while the internal timer bridges the one-second hardware heartbeat to longer user timeouts.

## Risks
PnP/BIOS configuration must allow MMIO programming. Resource allocation is manual and global. If the internal timer is delayed, the one-second hardware watchdog may expire even if user space timeout has not. Bootstatus is read from the control register before clearing behavior is not explicit here.

## Test/build signals
Build should cover PCI IDs and timer APIs. Runtime tests should cover MMIO allocation/config failure, busy region, BIOS already-enabled path, timeout range, internal refresh deadline loss, bootstatus detection, and remove cleanup ordering.
