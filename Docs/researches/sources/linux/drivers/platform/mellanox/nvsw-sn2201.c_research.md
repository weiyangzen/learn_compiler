# Research: sources/linux/drivers/platform/mellanox/nvsw-sn2201.c

## Purpose
`nvsw-sn2201.c` is the platform driver for the NVIDIA SN2201 switch platform. It brings up an LPC-backed CPLD I2C controller, creates the main I2C mux and CPLD client/regmap, registers board-management child drivers, and instantiates static and hotplug-managed I2C devices for power, fans, sensors, EEPROMs, LEDs, watchdog, and event reporting.

## Important APIs and Data Structures
- The platform driver is named `nvsw-sn2201` and binds ACPI ID `NVSN2201`.
- `struct nvsw_sn2201` stores selected IO, LED, watchdog, hotplug, and I2C platform data; child platform-device handles; static-device lists; deferred mux adapter number; and external-power-source mode.
- `nvsw_sn2201_regmap_conf` describes the CPLD's 8-bit register map with readable, writeable, volatile registers and default register values.
- Static `mlxreg_core_data` arrays define hotplug groups for PSU presence, power-good devices, fan EEPROMs, and ASIC/system events.
- `nvsw_sn2201_hotplug` and `nvsw_sn2201_busbar_hotplug` provide different hotplug masks depending on internal versus external power source.
- `nvsw_sn2201_led`, `nvsw_sn2201_regs_io`, and `nvsw_sn2201_wd` provide child platform data for LED, generic register I/O, and watchdog drivers.
- `nvsw_sn2201_i2c_completion_notify()` synchronizes board configuration after the LPC I2C controller has created the main bus.

## Control Flow
- Probe allocates state, checks DMI product SKU `HI168` to select external-power-source behavior, adds LPC IO resources to the platform device, selects static board-info arrays, and registers the `i2c_mlxcpld` controller child.
- The I2C completion callback creates the main PCA9548 mux, gets the CPLD adapter, creates a dummy CPLD I2C client, initializes the regmap, writes default registers, syncs regcache, and calls board configuration.
- Config init selects common IO/LED/watchdog data and either default or busbar hotplug data, then registers `mlxreg-io`, `leds-mlxreg`, `mlx-wdt`, and `mlxreg-hotplug` child platform devices.
- Post-init waits for the main mux deferred adapter, resolves adapters for static devices, and creates static I2C clients.
- Hotplug child data creates or destroys power and fan devices based on CPLD event bits; PSU and ASIC/system status events expose hwmon/uevent state.
- Remove unregisters child drivers, destroys static devices, releases the CPLD adapter, destroys the main mux device, and unregisters the LPC I2C controller.

## Dependencies
- Uses ACPI, DMI, platform resources, LPC IO resources, I2C, regmap, interrupts, Mellanox `mlxreg` platform data, MLX CPLD I2C controller data, generic `mlxreg-io`, `mlxreg-hotplug`, LED, and watchdog child drivers.
- Depends on SN2201 CPLD register definitions and board-specific I2C topology.
- DMI SKU determines whether PSU/power hotplug handling is included or a busbar/external-power subset is used.

## Integration Points
- ACPI creates the top platform device; the driver creates the lower I2C topology and management child devices.
- `mlxreg-io` exposes CPLD registers such as version, PSU controls, reset causes, QSFP power-good, and reset controls.
- `leds-mlxreg` exposes front-panel and fan LED controls.
- `mlx-wdt` provides watchdog behavior backed by CPLD watchdog registers.
- `mlxreg-hotplug` handles PSU, power, fan, and ASIC status events and creates I2C devices for present components.

## Risks
- Initialization is split across platform probe and asynchronous I2C completion; cleanup must account for partially created buses, muxes, clients, and children.
- Static global platform-data structures are assigned regmap pointers and used as child data; multiple instances would need per-instance copies.
- External-power-source detection depends on an exact DMI SKU string.
- Adapter numbers are hard-coded relative to physical bus and mux layout; topology changes can break child creation.
- Failure paths around adapter references and static-device creation must remain balanced to avoid leaked I2C adapter refs or clients.

## Test and Build Signals
- Build requires ACPI, DMI, I2C, regmap, interrupt, platform-device, MLX CPLD, `mlxreg-io`, `mlxreg-hotplug`, LED, and watchdog support.
- Probe success should register `i2c_mlxcpld`, create the main mux, create the CPLD regmap, register IO/LED/watchdog/hotplug children, and instantiate static I2C devices.
- Runtime tests should cover both normal and `HI168` external-power configurations, hotplug events for power/fan devices, LED and watchdog sysfs paths, and remove after partial initialization failure.
