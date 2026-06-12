# Research: sources/linux/drivers/pinctrl/microchip/pinctrl-mpfs-mssio.c

## Purpose

This file implements the PolarFire SoC MSSIO pinctrl driver. It configures MSSIO pad mux values and electrical settings such as bias, drive strength, input mode, clamp diode, lock-down, Schmitt/hysteresis, low-power controls, and bank voltage.

## Important APIs/Data Structures

- `struct mpfs_pinctrl` stores device state, the parent syscon regmap, the sysreg SCB regmap, pinctrl descriptor, registered pinctrl device, and a mutex.
- `struct mpfs_pinctrl_mux_config` is used by generic pinctrl helpers to carry per-group mux data.
- `mpfs_pinctrl_drive_strengths` maps register encodings to milliamp values, while `mpfs_pinctrl_bank_voltages` maps voltage encodings to microvolt values.
- Custom generic params `microchip,lockdown`, `microchip,clamp-diode`, and `microchip,input-buffer-mode` extend standard pinconf.
- `mpfs_pinctrl_pin_to_iomux_reg()` and `mpfs_pinctrl_pin_to_iocfg_reg()` compute register addresses for mux and IOCFG programming.
- `mpfs_pinctrl_pinconf_get()`, `mpfs_pinctrl_pinconf_generate_config()`, and `mpfs_pinctrl_pinconf_set()` implement the pinconf surface.

## Control Flow

- Probe obtains the parent syscon regmap, looks up `microchip,mpfs-sysreg-scb`, initializes a mutex, fills the descriptor with pinctrl, pinmux, pinconf, and custom param tables, then registers pinctrl.
- Pinctrl DT parsing uses generic helpers, while debug output reads mux and pad configuration registers.
- Pinmux selection iterates the pins in a selected group and writes the mapped mux function into each pin's IOMUX register under the mutex.
- Pinconf get reads IOCFG fields and returns standard or custom packed config values.
- Pinconf set converts each requested config into an IOCFG bitfield update, applies it to individual pins or all pins in a group, and updates bank voltage through the sysreg regmap when requested.

## Dependencies

- Linux pinctrl, pinmux, pinconf-generic, regmap, syscon, platform-driver, OF, and mutex APIs.
- Parent syscon regmap from the device's parent OF node and a separate `microchip,mpfs-sysreg-scb` syscon for bank voltage.
- Build selection through `CONFIG_PINCTRL_POLARFIRE_SOC`.

## Integration Points

- Device-tree binding uses compatible `microchip,mpfs-pinctrl-mssio`.
- Generic pinctrl DT nodes supply groups, functions, and pinconf properties, including the driver's Microchip-specific custom params.
- The IOMUX0 driver decides fabric-vs-MSSIO routing for peripherals; this driver configures the MSSIO pads themselves.
- Consumer drivers rely on pinctrl states to set both mux functions and pad electrical configuration.

## Risks

- Register address calculation is pin-number sensitive and includes bank gaps; off-by-one mistakes can write the wrong pad.
- Electrical config conversion accepts only values present in the fixed drive-strength and bank-voltage tables.
- The lock-down bit may make later pad reconfiguration impossible until reset or a hardware-specific unlock path.
- Group configuration loops write each pin independently, so partial success before an error can leave a mixed group state.
- The driver uses two regmaps with different hardware blocks; wrong DT syscon topology breaks probe or bank voltage updates.

## Test/Build Signals

- Build signal: compiled together with IOMUX0 under `CONFIG_PINCTRL_POLARFIRE_SOC`.
- Probe signal: compatible `microchip,mpfs-pinctrl-mssio` requires both parent syscon and `microchip,mpfs-sysreg-scb`.
- Runtime signal: pinctrl state selection should update IOMUX registers and IOCFG fields visible through debug reads.
- Pinconf signal: standard bias/drive/input/output style properties and custom Microchip properties should round-trip through set/get where supported.
