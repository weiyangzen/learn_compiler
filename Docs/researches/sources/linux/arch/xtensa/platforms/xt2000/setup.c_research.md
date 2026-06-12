# Research: sources/linux/arch/xtensa/platforms/xt2000/setup.c

**Purpose**
Provides XT2000 board setup, LED heartbeat/status display, serial platform devices, SONIC NIC registration, and reboot/poweroff handlers.

**Important APIs/Data Structures**
- Board helpers `led_print()`, `platform_setup()`, and `xt2000_heartbeat()`.
- Sys-off handlers `xt2000_power_off()` and `xt2000_restart()`.
- Platform devices for 8250 serial and `xtsonic`.

**Control Flow**
Early platform setup writes `LINUX` to the board LED display. Device init later registers the DUART-backed 8250 devices and the SONIC network device, starts a half-second heartbeat timer that blinks the last LED position, and installs restart/poweroff handlers. Poweroff disables interrupts and spins after updating the display; restart defers to `cpu_reset()`.

**Dependencies**
- Linux platform-device, serial8250, timer, reboot, and console infrastructure.
- XT2000 board constants from the platform headers.

**Integration Points**
- Plugged into the generic Xtensa platform callbacks via `platform_setup()` and `device_initcall()`.
- Supplies concrete board resources to generic 8250 and network drivers.

**Risks**
- Board setup is entirely fixed-address MMIO based; wrong constants or endian assumptions leave little fallback diagnostics.
- The poweroff path is a hard spin, appropriate for an eval board but not graceful hardware shutdown.

**Test/Build Signals**
- Build signal: always built for XT2000 and registers devices during initcalls.
- Runtime signal: LED text/heartbeat and registered serial/network devices are the main indicators.
