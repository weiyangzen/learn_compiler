# Research: sources/linux/drivers/thermal/renesas/rcar_thermal.c

## Purpose
Implements the older Renesas R-Car THS/TSC thermal sensor driver. It supports legacy tripless registration and OF thermal zones, handles shared or per-channel interrupts, converts compact CTEMP readings to milli-Celsius, and maintains sensor state across suspend/resume for affected Gen3 variants.

## Important APIs/data structures
- `struct rcar_thermal_common` stores shared IRQ/common-register state, device pointer, sensor list, and spinlock.
- `struct rcar_thermal_chip` describes per-compatible behavior: OF thermal use, `FILONOFF`, IRQ topology, suspend/resume needs, IRQ count, and CTEMP conversion bands.
- `struct rcar_thermal_priv` stores one sensor's MMIO base, zone, work item, lock, ID, and chip descriptor.
- Temperature functions: `rcar_thermal_update_temp()`, `rcar_thermal_get_current_temp()`, and `rcar_thermal_get_temp()`.
- IRQ/work functions: `rcar_thermal_irq()`, `rcar_thermal_work()`, `rcar_thermal_irq_enable()`, and `rcar_thermal_irq_disable()`.

## Control flow
- Probe allocates common state, enables runtime PM, maps optional common IRQ registers while requesting IRQs, then maps each sensor MMIO resource and registers a thermal zone for it.
- `rcar_thermal_update_temp()` enables comparator offset selection, samples `THSSR` until two consecutive CTEMP values match, configures edge interrupt thresholds around the current value, and returns the stable CTEMP band value.
- Temperature conversion uses one formula for older single-band chips and a split formula for Gen3-like two-band CTEMP behavior.
- IRQ handling reads shared status and mask registers, clears status, detects channel-specific rising/falling changes, disables that channel's IRQ, and schedules delayed work to restabilize measurements before updating the thermal zone.
- Non-OF legacy registration uses `thermal_zone_device_register_with_trips()` with a built-in critical trip at 90 C and an idle polling interval.
- Suspend/resume disables/re-enables Gen3 common enable bits and comparator state when the chip descriptor requires it.

## Dependencies
- Linux platform/OF, MMIO, IRQ, delayed work, thermal framework, hwmon helper, runtime PM, spinlocks, mutexes, and PM sleep helpers.
- Device-tree compatible match data selects one of three chip descriptors.

## Integration points
- Matches `renesas,rcar-thermal`, `renesas,rcar-gen2-thermal`, and selected `renesas,thermal-r8a*` compatibles.
- Registers either OF thermal zones or a legacy trip-based zone named `rcar_thermal`.
- Adds hwmon sysfs for OF thermal zones and cleans it during remove.
- Uses `system_freezable_wq` for delayed interrupt recovery work.

## Risks
- Stable temperature acquisition can fail after 128 attempts, producing `thermal sensor was broken`.
- Shared interrupt masking/status requires correct per-channel shifts; wrong chip metadata would misroute interrupts.
- Non-OF legacy mode has a hard-coded critical trip and polling delay.
- Suspend/resume handles only the first list entry for some chip state, which relies on shared hardware behavior.

## Test/build signals
- Build is controlled by `CONFIG_RCAR_THERMAL`.
- Probe logs the number of sensors probed.
- Runtime signals include rising/falling debug messages, delayed work thermal-zone updates, successful hwmon creation, and sane CTEMP-derived temperatures.
