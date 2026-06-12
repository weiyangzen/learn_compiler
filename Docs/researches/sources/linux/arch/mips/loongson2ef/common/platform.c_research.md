# Research: sources/linux/arch/mips/loongson2ef/common/platform.c

## Purpose
- Registers the Loongson 2 CPU frequency platform device when the processor revision supports clock modulation.

## Important APIs/Data Structures
- `loongson2_cpufreq_device` is a minimal `platform_device` named `loongson2_cpufreq`.
- `loongson2_cpufreq_init()` checks `current_cpu_data.processor_id` against `PRID_REV_LOONGSON2F` before calling `platform_device_register()`.

## Control Flow
- The `arch_initcall` either registers the device for 2F-and-later parts or returns `-ENODEV` so no cpufreq driver binds.

## Dependencies
- Uses processor revision definitions and the platform bus; it expects a separate cpufreq driver to consume the device.

## Integration Points
- Pairs with `lemote-2f/clock.c`, which exports the clock-modulation table and setter used by the driver.

## Risks
- Revision gating is coarse; if future-compatible parts diverge, the device may be wrongly exposed or hidden.

## Test/Build Signals
- A successful build is trivial; runtime confirmation is that only supported CPUs instantiate `loongson2_cpufreq` and expose cpufreq controls.
