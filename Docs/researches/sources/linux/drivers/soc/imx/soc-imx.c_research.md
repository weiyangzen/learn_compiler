# Research: sources/linux/drivers/soc/imx/soc-imx.c

## Purpose
This file registers legacy ARM Freescale i.MX SoC identity information with the Linux SoC bus. It maps the global `__mxc_cpu_type` to a human-readable SoC id, reads machine model and optional unique ID fuses, formats revision and serial number, and registers a `soc_device`.

## Important APIs and Data Structures
The main function is `imx_soc_device_init`, registered with `device_initcall`. It allocates `struct soc_device_attribute`, uses `soc_device_register`, reads `imx_get_soc_revision`, and uses `syscon_regmap_lookup_by_compatible` to read IIM/OCOTP UID registers for selected SoCs.

## Control Flow
The initcall returns early if `__mxc_cpu_type` is unset. Otherwise it reads the root model, switches on CPU type to choose SoC id and optional fuse compatible, reads the UID from the appropriate register layout, formats revision and serial strings, registers the SoC device, and frees allocations on failure.

## Dependencies
It depends on ARM i.MX CPU type globals, i.MX revision helpers, OF root properties, syscon/regmap access to OCOTP or IIM nodes, and SoC bus support.

## Integration Points
The registered SoC device exposes family, machine, SoC id, revision, and serial number to sysfs and user space. Fuse reads integrate with legacy i.MX DT nodes such as `fsl,imx6q-ocotp` and `fsl,imx51-iim`.

## Risks
Unknown CPU types register as `Unknown`. Missing root model or allocation failures abort registration. OCOTP lookup failures only log an error and leave UID zero. Different SoC families use different UID word orders, so incorrect CPU type mapping produces wrong serial numbers.

## Test and Build Signals
Build only when `CONFIG_ARM=y` and `CONFIG_ARCH_MXC` selects the object. Runtime signals include a populated `/sys/devices/soc0` with expected attributes on supported i.MX systems and graceful early return on non-i.MX.
