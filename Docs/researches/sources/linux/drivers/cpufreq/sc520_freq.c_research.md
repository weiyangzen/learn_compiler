# Research: sources/linux/drivers/cpufreq/sc520_freq.c

## Purpose
- Implements a minimal cpufreq driver for the AMD Elan SC520 by toggling a two-bit CPU control register field.

## Important APIs/Data Structures
- `sc520_freq_table[]`: only two frequencies, 100 MHz and 133 MHz.
- `cpuctl`: MMIO pointer to the CPU control register.
- `sc520_freq_get_cpu_frequency()` and `sc520_freq_target()`.

## Control Flow
- `sc520_freq_init()` matches the exact x86 CPU model, maps the MMCR CPU-control byte, and registers the cpufreq driver.
- `sc520_freq_cpu_init()` validates the CPU again, sets a fixed 1 ms transition latency, and exposes the static table.
- `sc520_freq_target()` disables interrupts, updates the low two bits of the control register, and re-enables interrupts.
- Exit unregisters the driver and unmaps the register.

## Dependencies
- Exact x86 model matching for AMD family 4 model 9.
- Direct MMIO mapping of the default MMCR base.

## Integration Points
- Registers as `"sc520_freq"`.
- Uses standard cpufreq frequency-table verification.

## Risks
- The file assumes the default MMCR base address and a very small set of hardware states.
- No explicit transition notifications are sent around the low-level register write.
- Only a single CPU model and a single register layout are supported.

## Test/Build Signals
- `MODULE_DEVICE_TABLE(x86cpu, sc520_ids)` provides build/runtime matching.
- Probe logs an explicit remap failure if MMIO setup does not work.
