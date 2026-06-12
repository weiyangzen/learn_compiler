# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/isp_v4_1_1.c

## Purpose
This file wires AMD ISP v4.1.1 into the amdgpu ISP abstraction. It advertises the `amdgpu/isp_4_1_1.bin` firmware, creates MFD child devices for capture, ISP I2C, and ISP GPIO/pinctrl resources, and binds the capture and I2C devices to a generic PM domain backed by SMU-controlled ISP power gating. The implementation also adds platform-specific GPIO lookup tables for OMNI5C10 camera sensor enable lines.

## Important APIs/Data Structures
- `isp_v4_1_1_set_isp_funcs()` installs the static `isp_v4_1_1_funcs` table into `struct amdgpu_isp`.
- `isp_v4_1_1_funcs` provides `hw_init`, `hw_fini`, `hw_suspend`, and `hw_resume` callbacks consumed by the generic amdgpu ISP layer.
- `isp_poweron()` and `isp_poweroff()` implement `generic_pm_domain` power callbacks through `amdgpu_dpm_set_powergating_by_smu()`.
- `isp_set_performance_state()` maps generic PM performance states to `PP_ISPXCLK` and `PP_ISPICLK` soft frequency requests.
- `isp_gpio_table` and `isp_sensor_gpio_table` are Linux GPIO lookup tables used to bind named GPIOs to camera/ISP child drivers.
- `isp_4_1_1_int_srcid[]` maps eight ISP ring-buffer write-pointer interrupt source IDs into Linux IRQ resources.

## Control Flow
`hw_init` first validates MMIO size and asks ACPI for an ISP4 camera device. If no valid platform is found, it logs at debug level and returns success so GPU initialization can continue without ISP. For OMNI5C10 ACPI devices, it registers GPIO lookup tables. It initializes a generic PM domain, allocates three `mfd_cell` entries and resource arrays, fills capture memory and IRQ resources, fills the I2C and GPIO MMIO resources, and adds the capture/I2C cells as hotplug MFD devices. It then walks children and attaches valid MFD devices to the PM domain, marks them as syscore-managed through the parent, and finally adds the pinctrl child separately.

`hw_fini` removes children from the genpd, removes all MFD children, and frees the allocated arrays and platform data. Suspend and resume walk the same child list and call `pm_runtime_force_suspend()` or `pm_runtime_force_resume()`.

## Dependencies
The file depends on Linux MFD, GPIO lookup, runtime PM, generic PM domains, ACPI ISP discovery, and the amdgpu SMU/DPM interface. It includes `amdgpu.h` and `isp_v4_1_1.h`, and indirectly relies on definitions from `amdgpu_isp.h`, including `struct amdgpu_isp`, `struct isp_platform_data`, and `ISP_REGS_OFFSET_END`.

## Integration Points
The top-level amdgpu ISP IP code calls `isp_v4_1_1_set_isp_funcs()` during version selection. The generated MFD devices expose `amd_isp_capture`, `amd_isp_i2c_designware`, and `amdisp-pinctrl` child drivers. Power management integrates with genpd, runtime PM, and SMU power-gating controls. Interrupts integrate through `amdgpu_irq_create_mapping()` rather than direct IRQ numbers.

## Risks
Resource lifetime is spread across multiple allocations and MFD add steps; an initialization failure uses a single cleanup path but does not undo GPIO lookup-table registration. The ACPI probe path intentionally returns success when no ISP platform is detected, which avoids GPU init failures but can hide ISP enablement problems unless debug logs are reviewed. The `adev->rmmio_size < 0x5289` check is a coarse guard; resource end addresses later use larger ISP offsets relative to `rmmio_base`.

## Test/Build Signals
Build coverage requires the amdgpu ISP and MFD dependencies enabled. Runtime signals include creation of the three MFD child devices, successful genpd attachment for capture/I2C devices, successful PM suspend/resume child walks, and absence of `failed to initialize genpd`, `add mfd hotplug device failed`, or allocation failure logs.
