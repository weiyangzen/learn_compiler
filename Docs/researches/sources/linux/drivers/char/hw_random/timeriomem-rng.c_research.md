# Research: sources/linux/drivers/char/hw_random/timeriomem-rng.c

## Purpose
Implements a generic hwrng frontend for hardware that exposes fresh random data by periodically updating a single 32-bit MMIO location. Instead of hardware-ready bits, the driver uses an `hrtimer` and completion to model when a new value should be available.

## Important APIs/Data Structures
- `struct timeriomem_rng_private`: MMIO base, update period, freshness flag, hrtimer, completion, and embedded `struct hwrng`.
- `timeriomem_rng_read()`: waits for the completion, reads one or more 32-bit samples spaced by the configured period, then rearms the timer.
- `timeriomem_rng_trigger()`: marks data present and completes waiting readers.
- `timeriomem_rng_probe()`: parses platform/DT configuration and initializes the timer/completion pair.

## Control Flow
- Probe validates either platform data or DT, maps the resource, ensures 32-bit alignment/width, loads `period` and optional `quality`, initializes the completion and hrtimer, marks initial data present, and registers hwrng.
- Reads may return immediately in nonblocking mode if `present` is false; otherwise they wait for completion, read one 32-bit value, optionally sleep and read more if `wait` is true and the caller requested enough space, then clear `present` and start the timer for the next generation period.
- Remove cancels the timer.

## Dependencies
- Platform bus, DT/property parsing or `struct timeriomem_rng_data`, hrtimer/completion infrastructure, hwrng core.

## Integration Points
- OF compatible `timeriomem_rng`.
- Serves as an adapter for platforms without a richer RNG protocol, relying on externally supplied timing characteristics.

## Risks
- Correctness depends entirely on the configured period matching hardware behavior; a bad period can cause stale reads or unnecessary blocking.
- The read loop assumes 32-bit values only.
- `present` is not locked; synchronization relies on completion/timer behavior and simple flag semantics.

## Test/Build Signals
- Probe logs the mapped address and configured microsecond period.
- Misconfiguration is caught by missing `period`, missing platform data, or unaligned/too-small MMIO resources.
