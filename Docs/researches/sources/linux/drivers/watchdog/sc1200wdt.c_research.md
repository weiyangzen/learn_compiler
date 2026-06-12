# Research: sources/linux/drivers/watchdog/sc1200wdt.c

## Purpose
This legacy driver supports the National Semiconductor PC87307/PC97307 watchdog component, commonly associated with SC1200 systems. It exposes `/dev/watchdog` through a miscdevice and accesses Super I/O power-management indexed registers through I/O ports.

## Important APIs/Data Structures
- Module parameters `io`, `timeout`, `nowayout`, and optional `isapnp` select the I/O base and probing mode.
- Indexed register helpers `sc1200wdt_read_data()` and `sc1200wdt_write_data()` serialize PMIR/PMDR access with `sc1200wdt_lock`.
- `sc1200wdt_start()` configures WDCF and writes WDTO; `stop()` writes zero to WDTO.
- Optional PnP driver detects `NSC0800` and provides I/O port resources.
- `sc1200wdt_fops` implements the miscdevice watchdog ABI.

## Control Flow
Module init optionally registers the PnP driver. If no PnP device is used, an `io` parameter is required; the driver reserves the I/O region, probes PMC3 default bits, registers a reboot notifier, and registers `/dev/watchdog`. Open enforces single-open, clamps timeout to 255 minutes, starts hardware, and logs. Writes scan for magic `V` when allowed and reload WDTO. Release stops only after magic close; otherwise reloads. Ioctls support support/status/bootstatus, enable/disable, keepalive, and set/get timeout, converting the seconds API to minutes.

## Dependencies
- I/O port access to PMIR/PMDR indexed Super I/O registers.
- Optional ISA PnP support with ID `NSC0800`.
- Miscdevice watchdog ABI and reboot notifier.

## Integration Points
The driver registers `/dev/watchdog` directly and uses either PnP or manual `io=` configuration to find hardware. It reports status via WDST and disables on reboot notifier.

## Risks
- Manual `io=` configuration is mandatory when PnP is not used; wrong ports can affect unrelated hardware.
- Timeout API truncates seconds to minutes with `new_timeout /= 60`, so sub-minute requested values become zero and disable/near-disable behavior must be considered.
- Probe based on PMC3 default low nibble can fail if firmware changed related functions.
- Global state supports only one device.

## Test/Build Signals
Build should cover both `CONFIG_PNP` and non-PNP configurations. Runtime tests should verify PnP detection, manual `io=` path, PMC3 probe, timeout conversion, magic close, status reporting, and reboot notifier stop.
