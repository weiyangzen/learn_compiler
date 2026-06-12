# Research: sources/linux/drivers/platform/mellanox/mlx-platform.c

## Purpose

`mlx-platform.c` is the top-level Mellanox/NVIDIA platform driver for a family of switch, modular, rack, chassis, and smart-switch systems. It detects supported boards through DMI, creates the root `mlxplat` platform device, maps the board-management CPLD either through LPC I/O space or through Lattice FPGA PCI bridges, builds a regmap over the CPLD register window, and then instantiates the functional child drivers that expose hotplug events, LEDs, register I/O attributes, fan control, watchdogs, I2C muxes, and optional DPU devices.

The file is intentionally table-heavy. Most board-specific behavior is expressed as static platform data: CPLD register offsets, bit masks, I2C mux layouts, hotplug event descriptors, LED descriptors, register I/O descriptors, fan descriptors, watchdog register sets, DPU descriptors, regmap defaults, and DMI match callbacks that select the right combination for each hardware family.

## Important APIs and Data Structures

- `struct mlxplat_priv` is the runtime state for the root platform device. It stores child `platform_device` handles, the CPLD `regmap`, hotplug resource pointers, I2C-main initialization status, and the optional FPGA IRQ.
- `MLXPLAT_CPLD_LPC_REG_*` constants define the 8-bit CPLD register address map used by all tables and regmap accessors. The file assumes a 256-byte CPLD register range.
- `struct i2c_mux_reg_platform_data` arrays, such as `mlxplat_default_mux_data`, `mlxplat_extended_mux_data`, `mlxplat_modular_mux_data`, `mlxplat_rack_switch_mux_data`, and `mlxplat_ng800_mux_data`, describe mux parent bus numbers, base adapter numbers, mux register addresses, and selected channel values.
- `struct mlxreg_core_hotplug_platform_data`, `struct mlxreg_core_item`, and `struct mlxreg_core_data` tables describe hotplug/event domains for PSUs, power units, fans, ASIC health, line cards, EROT, power buttons, smart-switch DPUs, and related CPLD event/mask/status registers.
- `struct mlxreg_core_platform_data` tables describe child drivers for `leds-mlxreg`, `mlxreg-io`, `mlxreg-fan`, and `mlx-wdt`.
- `struct regmap_config` variants select board-family-specific register defaults while sharing `mlxplat_mlxcpld_reg_read()`, `mlxplat_mlxcpld_reg_write()`, and the readable/writeable/volatile register predicates.
- `struct dmi_system_id mlxplat_dmi_table[]` maps board names, product SKUs, vendors, and product names to `mlxplat_dmi_*_matched()` callbacks. These callbacks set global configuration pointers before registering the root `mlxplat` platform device.
- `mlxplat_lpc_resources[]` describes the LPC I2C controller and CPLD register I/O regions. `mlxplat_mlxcpld_resources[]` declares the system IRQ resource named `mlxreg-hotplug`.

Important local APIs are:

- `mlxplat_register_platform_device()` registers the root `mlxplat` device with LPC resources.
- `mlxplat_probe()` performs logic-device setup, private allocation, regmap setup, default register writes, I2C setup, regcache sync, and reboot notifier registration.
- `mlxplat_remove()` unregisters child devices and releases the CPLD/FPGA mapping path.
- `mlxplat_platdevs_init()` registers non-I2C child platform devices.
- `mlxplat_i2c_main_init()` registers the `i2c_mlxcpld` controller and triggers mux/device topology setup.
- `mlxplat_mlxcpld_verify_bus_topology()` shifts mux and hotplug bus numbers when the expected parent I2C bus number is already occupied.
- `mlxplat_mlxcpld_check_wd_capability()` reads CPLD capability bits and may switch configured watchdog data to type-3 register definitions.
- `mlxplat_reboot_notifier()` and `mlxplat_poweroff()` implement board reset/halt behavior for selected platforms.

## Control Flow

Module initialization starts in `mlxplat_init()`. It first calls `dmi_check_system(mlxplat_dmi_table)`. A matching DMI entry invokes one of the `mlxplat_dmi_*_matched()` callbacks, which selects board-family globals: maximum adapter count, mux count/data, hotplug data, LED data, register I/O data, fan data, watchdog data, DPU data, I2C data, optional regmap config, and optional poweroff/reboot hooks. Each successful callback calls `mlxplat_register_platform_device()`, creating the root `mlxplat` platform device. After DMI matching, `mlxplat_init()` registers `mlxplat_driver`.

Probe begins in `mlxplat_probe()`. For ACPI-created devices it fetches a GPIO IRQ with `acpi_dev_gpio_irq_get()` and assigns `mlxplat_dev = pdev`. It then calls `mlxplat_logicdev_init()`, which prefers PCI FPGA bridge setup through `mlxplat_pci_fpga_devices_init()`. If the Lattice bridge devices are absent, it falls back to `mlxplat_lpc_cpld_device_init()` and maps the LPC CPLD register region. After that, probe allocates `struct mlxplat_priv`, stores hotplug resources and IRQ state, picks the default regmap config if no DMI callback selected one, creates the regmap, writes the selected default register values into hardware, initializes the I2C main bus path, synchronizes the regcache back to hardware, and registers the selected reboot notifier.

I2C setup is staged. `mlxplat_i2c_main_init()` verifies the expected bus topology, updates mux parent/base numbers if a different free physical adapter number must be used, attaches the CPLD regmap and driver handle to `mlxplat_i2c`, and registers an `i2c_mlxcpld` platform device. Completion notification from that driver calls `mlxplat_i2c_main_completion_notify()`, which invokes `mlxplat_i2c_mux_topology_init()`. The mux topology registers `i2c-mux-reg` devices under the main I2C controller and then calls `mlxplat_platdevs_init()` to register hotplug, LED, register I/O, fan, watchdog, and DPU child devices. If the main I2C controller was not immediately available, status flags ensure mux and child setup runs after notification.

Removal reverses the probe order. `mlxplat_remove()` clears `pm_power_off` if set, unregisters the reboot notifier, tears down platform child devices and I2C mux/main devices via `mlxplat_i2c_main_exit()`, and releases either PCI FPGA bridge resources or the LPC path via `mlxplat_logicdev_exit()`. Module exit unregisters the root platform device and platform driver.

## Dependencies

This source depends on Linux platform-driver, DMI, ACPI, I2C, I2C mux, PCI, I/O mapping, regmap, reboot notifier, and platform-data APIs. The direct headers include `linux/dmi.h`, `linux/i2c.h`, `linux/i2c-mux.h`, `linux/io.h`, `linux/pci.h`, `linux/platform_device.h`, `linux/platform_data/i2c-mux-reg.h`, `linux/platform_data/mlxreg.h`, `linux/reboot.h`, and `linux/regmap.h`.

Runtime child-driver dependencies are named by platform-device strings: `i2c_mlxcpld`, `i2c-mux-reg`, `mlxreg-hotplug`, `leds-mlxreg`, `mlxreg-io`, `mlxreg-fan`, `mlx-wdt`, and `mlxreg-dpu`. The file also depends on Lattice PCI device IDs for FPGA-backed systems and on DMI identifiers such as `VMOD0001`, `VMOD0010`, `VMOD0019`, and Mellanox product-name prefixes.

The build signal in the local source tree is `drivers/platform/mellanox/Makefile`, where `obj-$(CONFIG_MLX_PLATFORM) += mlx-platform.o`. The platform subtree itself is reached from `drivers/platform/Makefile` through `obj-$(CONFIG_MELLANOX_PLATFORM) += mellanox/`.

## Integration Points

The main integration point is the `mlxplat` platform driver. DMI callbacks create the root `mlxplat` platform device, and `mlxplat_driver` binds to it with synchronous probing. The ACPI match table also accepts `"MLNXBF49"` and uses ACPI GPIO IRQ lookup for FPGA interrupt wiring.

The CPLD regmap is the shared contract between this driver and all child platform devices. `mlxplat_platdevs_init()` assigns `priv->regmap` into the selected platform-data structures before registering children, so hotplug, LED, register I/O, fan, and watchdog drivers all operate on the same CPLD register map. Hotplug resources carry the named IRQ resource for `mlxreg-hotplug`; ACPI systems can override the IRQ through `priv->irq_fpga`.

The I2C integration is layered: the file registers an `i2c_mlxcpld` controller, then `i2c-mux-reg` muxes, then the rest of the board-management devices after mux topology completion. Hotplug descriptors also include `i2c_board_info` records for devices such as PSUs, fans, line cards, and DPUs, allowing hotplug events to create or remove downstream I2C clients on the selected adapters.

Power-management integration is limited and board-selective. L1 switch matching assigns `pm_power_off = mlxplat_poweroff` and sets a reboot notifier. The reboot notifier writes reset bits in the CPLD on `SYS_RESTART` when the reset status bit indicates CPLD-mediated reset handling is available.

## Risks

- The file relies heavily on mutable global pointers selected by DMI callbacks. A wrong or overly broad DMI match can bind the wrong mux layout, register defaults, event masks, or child driver set to a board.
- Several DMI callbacks mutate shared static mux arrays in place by assigning `.values`, `.n_values`, `.parent`, and `.base_nr`. Because `mlxplat_mlxcpld_verify_bus_topology()` can shift parent/base bus numbers, repeated load/unload cycles or multiple instances would be sensitive to stale global state.
- Register policy is centralized in large `switch` statements for readable, writeable, and volatile CPLD registers. Adding a new table entry without updating these predicates can produce regmap access failures or stale cached values.
- Probe has multiple staged registration paths. Error unwinding mostly mirrors registration order, but the watchdog and DPU failure paths share the loop index `i`; care is needed when changing the number or ordering of child device registration loops.
- `devm_ioremap()` is used for PCI bridge memory, but exit manually calls `iounmap()` through `mlxplat_pci_fpga_device_exit()`. Any change to mapping ownership should verify that cleanup semantics remain valid.
- The I2C topology verifier assumes Linux adapter numbers can be shifted safely and propagates a single `shift_nr` into hotplug data. Board tables that hard-code downstream adapter numbers need to remain consistent with this shifting logic.
- Board reset, halt, watchdog, and power-control registers are hardware-sensitive. Incorrect defaults or masks can affect system availability, fan control, or reset behavior.

## Test and Build Signals

- Compile coverage is controlled by `CONFIG_MELLANOX_PLATFORM` for the platform/mellanox directory and `CONFIG_MLX_PLATFORM` for `mlx-platform.o`.
- A basic build signal is that this file must compile with the platform-data types from `linux/platform_data/mlxreg.h`, I2C mux register platform data, regmap, PCI, DMI, and ACPI support available.
- Runtime probe requires a matching DMI entry, or an ACPI-created `mlxplat` device matching `"MLNXBF49"`. Without DMI match, `mlxplat_init()` returns `-ENODEV`.
- Hardware bring-up signals include successful CPLD mapping through either Lattice PCI bridges or LPC I/O, successful `devm_regmap_init()`, default register writes, `i2c_mlxcpld` registration, `i2c-mux-reg` registration, child device registration, and `regcache_sync()`.
- Negative-path signals include errors from `pci_enable_device()`, `pci_request_region()`, DMA mask setup, I/O mapping, I2C adapter topology verification, platform-device registration, watchdog capability reads, and reboot notifier registration.
- Functional testing should exercise representative DMI families because each selects a different mix of mux layout, hotplug data, regmap defaults, fan/LED/register data, watchdog type, and optional DPU/poweroff behavior.
