# Research: sources/linux/drivers/clk/x86/clk-lpss-atom.c

## Purpose
This file registers a simple fixed-rate 100 MHz free-running LPSS clock for Intel Atom platforms.

## Important APIs/Data Structures
- `struct lpss_clk_data` comes from platform data and is allocated as driver data.
- `lpss_atom_clk_probe()` registers a fixed-rate clock named `lpss_clk` and stores it in the driver data.
- `lpss_atom_clk_init()` registers the platform driver.

## Control Flow
- Probe allocates state, registers a fixed-rate clock on the device, and stores it with `platform_set_drvdata()`.
- There is no custom remove routine; resource cleanup relies on device-managed registration.

## Dependencies
- Depends on Intel LPSS platform support and common clock framework fixed-rate registration.

## Integration Points
- Provides the canonical LPSS free-running clock expected by Intel LPSS consumers.

## Risks
- The driver exports only one hard-coded frequency and name; any platform variation requires code changes elsewhere.
- Because initialization is separate in `lpss_atom_clk_init()`, the caller must ensure that function is invoked from platform setup code.

## Test/Build Signals
- Build success requires `CONFIG_X86_INTEL_LPSS`.
- Runtime signal is successful platform driver registration and the presence of `lpss_clk`.
