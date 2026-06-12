# Research: sources/linux/drivers/watchdog/lenovo_se10_wdt.c

## Purpose
Watchdog driver for Lenovo SE10 systems. It talks to an embedded controller through LPC configuration ports, BRAM registers, and command/data ports, with DMI-created platform-device binding.

## Important APIs/data structures
- `struct se10_wdt` embeds the watchdog_device.
- Global `bram_base` holds the Super-I/O discovered BRAM base address.
- Helpers `set_bram()`, `send_cmd()`, `wdt_ping()`, and `wdt_get_time()` implement EC communication.
- DMI table creates the platform device only on supported Lenovo SE10 models.

## Control flow
Init registers the platform driver and creates a platform device from DMI matches. Probe reserves the config ports, verifies chip ID `0x5632`, reads the BRAM base, allocates state, initializes watchdog limits, writes the default timeout to BRAM, applies module timeout/nowayout, and registers the watchdog. Start writes the enable bit to `CUS_WDT_SWI`; set-timeout writes `CUS_WDT_CFG`; stop clears `CUS_WDT_SWI`; ping sends `CUS_WDT_FEED`; get-timeleft sends `CUS_WDT_CNT` and reads the EC data port.

## Dependencies
Depends on DMI, x86 I/O port access, muxed I/O region reservation, platform-device creation, and watchdog core.

## Integration points
The DMI table gates platform-device creation for named ThinkEdge SE10 variants. Userspace uses watchdog core; EC communication occurs through fixed LPC/EC ports and BRAM offsets.

## Risks
Fixed I/O ports and busy-wait loops require correct EC behavior. `wait_for_buffer()` exits after a small loop but returns no error, so command failures may be silent. `wdt_get_time()` returns `-EBUSY` through an unsigned value if the command region is unavailable. DMI matching must be accurate to avoid probing unsupported hardware.

## Test/build signals
Build with DMI, platform, and watchdog support on I/O-port systems. Runtime signals include DMI-created device, chip ID detection, watchdog registration, EC feed command success, and time-left reads.
