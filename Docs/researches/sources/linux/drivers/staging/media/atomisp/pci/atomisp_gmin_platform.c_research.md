# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_gmin_platform.c

## Purpose
This file provides legacy GMIN/ACPI platform glue for AtomISP camera sensors. It discovers per-sensor CSI configuration, clocks, GPIOs, regulators, PMIC control paths, EFI/DMI/DSM quirks, and registers sensor subdevices for AtomISP.

## Important APIs/Data Structures
`struct gmin_subdev` tracks one sensor's V4L2 subdev, PMC clock, GPIOs, regulators, CSI port/lane/format/bayer settings, power state flags, PMIC I2C address, and AXP regulator override registers.

Global arrays include `gmin_subdevs` and `pdata_subdevs`; `pdata_subdevs` is returned by `atomisp_platform_get_subdevs`. Exported APIs include `atomisp_platform_get_subdevs`, `atomisp_register_i2c_module`, `atomisp_gmin_remove_subdev`, `atomisp_register_sensor_no_gmin`, `atomisp_unregister_subdev`, `gmin_camera_platform_data`, and `gmin_get_var_int`.

The file defines platform-data callback tables `pmic_gmin_plat` and `acpi_gmin_plat` for GPIO, regulator, clock, and CSI setup callbacks consumed by sensor drivers.

## Control Flow
Sensor platform-data creation calls `gmin_camera_platform_data`. It detects the PMIC, allocates a free `gmin_subdev` slot, records CSI format/bayer defaults, parses ACPI/DMI/EFI configuration in `gmin_subdev_add`, and returns either PMIC-backed or ACPI-PM-backed callback operations depending on whether a PMC clock was acquired.

Configuration lookup prefers DMI hardcoded overrides, then sensor `_DSM` entries for non-GMIN variables, then EFI variables. ACPI `_PR0` clock resources are parsed to infer PMC clock number and default CSI port, with fallbacks to EFI/DMI `CamClk`.

Power callbacks manipulate GPIOs, regulators, ACPI device power states, or PMIC registers depending on platform. Shared 1.8 V and 2.8 V rails are protected by `gmin_regulator_mutex` and enable counts. AXP, TI Dollar Cove, Crystal Cove, and regulator-driver paths have separate register/control handling.

Registration APIs fill `pdata_subdevs` with subdev pointers, CSI ports, and lane counts. Non-GMIN registration allocates `camera_mipi_info` directly and applies ACPI overrides if available. Unregistration frees GPIO/regulator resources and hostdata.

## Dependencies
The file depends on ACPI, EFI runtime variables, DMI matching, I2C, clock framework, GPIO descriptors, regulator framework, Intel SoC PMIC helpers, PCI quirks, and AtomISP platform headers. It also references hardware revision macros such as `IS_ISP2401`.

## Integration Points
Sensor drivers call these exported functions to obtain platform callbacks or register themselves with AtomISP. AtomISP platform enumeration consumes `atomisp_platform_get_subdevs`. `camera_mipi_info` attached as subdev hostdata is later read by AtomISP input/CSS configuration code. The PCI fixup disables broken BYT PCI runtime PM so AtomISP's own power management can work.

## Risks
This is highly platform-quirk-dependent code. Incorrect DMI/EFI/DSM values can choose the wrong CSI port, lane count, or clock. Shared regulator enable counts can become unbalanced if callbacks fail after state flags are changed. Direct PMIC writes depend on ACPI OpRegion support and correct register constants. Some ACPI PM assumptions are explicitly documented as unreliable. The global fixed-size subdev arrays can overflow on unexpected hardware.

## Test/Build Signals
Build requires the platform, PMIC, ACPI, EFI, regulator, GPIO, and media headers. Runtime signals include PMIC detection logs, successful clock acquisition/rate setting, correct DMI/DSM/EFI variable resolution, sensor power sequencing without regulator warnings, populated `pdata_subdevs`, and working stream start on systems needing GMIN callbacks.
