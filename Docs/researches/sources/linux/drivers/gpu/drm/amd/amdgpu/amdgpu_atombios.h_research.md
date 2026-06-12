# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_atombios.h

## Purpose
This header defines the public legacy ATOM BIOS interface used by AMDGPU code. It declares data structures for PLL dividers, memory timing tables, voltage tables, and GPIO/I2C lookup, and it exposes the parser/control functions implemented by `amdgpu_atombios.c`.

## Important APIs/Data Structures
- `struct atom_clock_dividers` describes ATOM-computed PLL output fields, including post/ref dividers, integer/fractional feedback dividers, flags, VCO mode, real clock, and CI-era post divider fields.
- `struct atom_mpll_param` captures memory PLL parameters for SI-era memory clock programming.
- Memory constants and structures describe memory types, memory info, memory clock ranges, MC register entries, MC register addresses, and full MC register tables.
- `struct atom_voltage_table_entry` and `struct atom_voltage_table` represent GPIO voltage lookup-table results with masks, phase delay, and up to 32 entries.
- Function declarations cover I2C/GPIO lookup/init, connector parsing, clock/GFX/VRAM queries, spread-spectrum, clock dividers, SI-only voltage/PLL/MC helpers, virtualization table detection, scratch register control, byte swapping, data table access, initialization/fini, and sysfs setup.

## Control Flow
- The header itself has no runtime control flow. Its declarations define the call surface used by AMDGPU initialization, display setup, power-management, and legacy ASIC support.
- Conditional compilation under `CONFIG_DRM_AMDGPU_SI` exposes SI-specific PLL, voltage, and MC register APIs only when Southern Islands support is enabled.

## Dependencies
- It assumes AMDGPU core types such as `struct amdgpu_device`, `struct amdgpu_gpio_rec`, `struct amdgpu_i2c_bus_rec`, and `struct amdgpu_atom_ss` are visible to includers through surrounding AMDGPU headers.
- It is tightly coupled to ATOM BIOS table semantics and memory/voltage constants used by `amdgpu_atombios.c`.

## Integration Points
- `amdgpu_atombios.c` provides the implementations for all declared functions and consumes the structures defined here.
- Display code uses connector, GPIO, HPD, and I2C APIs; power/clock code uses PLL, spread-spectrum, voltage, and MC register APIs; startup/shutdown code uses init/fini/sysfs functions.
- The atomfirmware path is separate but coexists through shared initialization decisions in `amdgpu_atombios.c`.

## Risks
- Public structure layouts must match their implementation assumptions, especially bitfield order under `__BIG_ENDIAN`.
- The duplicated declaration of `amdgpu_atombios_get_clock_dividers()` should remain type-identical; mismatched future edits would create compiler or ABI confusion inside the driver.
- Callers must only use SI-only functions when the build config exposes them.

## Test/Build Signals
- Header compile coverage is provided by building AMDGPU with legacy ATOM support and with both enabled/disabled `CONFIG_DRM_AMDGPU_SI`.
- Cross-endian builds are relevant because `atom_clock_dividers` and `atom_mpll_param` use endian-conditioned bitfields.
