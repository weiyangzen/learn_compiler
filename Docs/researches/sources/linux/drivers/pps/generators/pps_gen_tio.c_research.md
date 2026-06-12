# Research: sources/linux/drivers/pps/generators/pps_gen_tio.c

## Purpose
This file implements an Intel PMC Time-Aware IO PPS generator. It programs TIO compare registers against the x86 ART clock and uses an hrtimer to schedule precise one-second pulse generation.

## Important APIs/Data Structures
`struct pps_tio` stores generator source info, the registered `pps_gen_device`, hrtimer, MMIO base, previous event count, lock, and device pointer. Register helpers access `TIOCTL`, `TIOCOMPV`, and `TIOEC`. `pps_tio_gen_enable()` is the generator enable callback; `pps_tio_get_time()` returns a system snapshot. `hrtimer_callback()` programs the next compare and detects missed events. The ACPI match table accepts `INTC1021` through `INTC1024`.

## Control Flow
Probe verifies known-frequency TSC and ART CPU features, allocates state, fills generator callbacks, registers with the PPS generator core, maps MMIO, disables TIO, initializes the hrtimer and spinlock, and stores driver data. Enabling verifies the timekeeping clocksource has an ART base, configures TIO as output toggling edge, and starts an absolute realtime hrtimer for the first event. Each hrtimer callback checks whether the hardware event count advanced, verifies it is not too late, converts the next realtime expiry to ART cycles, writes the compare value, and forwards the timer by half a second. On missed events or failed conversion it disables hardware and reports `PPS_GEN_EVENT_MISSEDPULSE`. Remove cancels the timer, disables TIO, and unregisters the generator.

## Dependencies
The driver depends on platform/ACPI matching, x86 CPU feature checks, ART/base-clock time conversion, hrtimers, MMIO, non-atomic 64-bit hi/lo writes, spinlocks with cleanup guards, and PPS generator core APIs.

## Integration Points
It registers a `pps-genN` userspace device through `pps_gen_register_source()`. Userspace enables it through generator ioctl or sysfs; the hardware output is observed externally. The driver relies on the kernel timekeeping subsystem to translate realtime deadlines to ART values.

## Risks
Probe registers the generator before mapping MMIO; if mapping fails the current code returns without explicitly unregistering the generator. Timing depends on `SAFE_TIME_NS`, ART conversion, and hardware delay compensation. If event count does not advance or the callback is late, the driver disables the generator and reports a missed pulse. It requires both platform hardware and timekeeping support tied to ART.

## Test/Build Signals
Build output is `pps_gen_tio` under `CONFIG_PPS_GENERATOR_TIO`. Runtime signals include ACPI probe on matching Intel devices, `/dev/pps-genN` creation, successful enable only when ART-based timekeeping is available, and missed-pulse events/logs when hardware events do not occur on schedule.
