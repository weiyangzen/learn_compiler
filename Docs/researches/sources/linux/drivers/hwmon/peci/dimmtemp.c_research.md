# Research: sources/linux/drivers/hwmon/peci/dimmtemp.c

## Purpose
This auxiliary-bus hwmon driver exposes DIMM temperature and threshold sensors over Intel PECI for multiple Xeon generations.

## Important APIs/Data Structures
- `struct peci_dimmtemp` stores the PECI device, generation metadata, delayed detection work, per-DIMM temperature and threshold caches, labels, populated-DIMM bitmap, and retry count.
- `struct dimm_info` defines generation-specific channel/rank limits, DIMM index limits, minimum PECI revision, and a threshold-reading callback.
- `get_dimm_temp()` reads `PECI_PCS_DDR_DIMM_TEMP`; `update_thresholds()` dispatches through the generation callback and extracts max/crit fields.
- `check_populated_dimms()` builds `dimm_mask`, defers detection while memory training is incomplete, and eventually treats persistent all-empty state as no DIMMs.
- Generation-specific `read_thresholds_*()` functions use PECI PCI or MMIO access to memory-controller registers.

## Control Flow
Probe allocates state, names the hwmon device by CPU socket, warns on low PECI revision, initializes autocancel delayed work, and calls `create_dimm_temp_info()`. That function checks populated DIMMs; on transient failure it schedules a retry after five seconds, on no DIMMs it exits without registering hwmon, and on success it creates labels and registers hwmon channel info. Runtime reads use `dimmtemp_read()` for input, max, and crit attributes, with per-sensor cache throttling from `common.h`.

## Dependencies
- Uses auxiliary bus, PECI core, PECI CPU helpers, devm delayed work, hwmon-with-info registration, bitmaps, bitfields, workqueues, jiffies, and `linux/units.h`.
- Depends on `common.h` for cache state and update intervals.
- Imports the `PECI_CPU` namespace and is selected by `SENSORS_PECI_DIMMTEMP`.

## Integration Points
- Bound by auxiliary device names `peci_cpu.dimmtemp.*`.
- Exposes one hwmon temp channel per populated DIMM, labeled like `DIMM A1`.
- Works with platform boot timing by retrying DIMM detection until PECI data becomes stable or the no-DIMM retry limit is reached.

## Risks
- Detection intentionally defers on non-`-EINVAL` PECI failures and empty masks; persistent platform issues can delay sensor registration.
- Threshold register maps are CPU-generation specific and hard-coded, so new generations require careful mapping updates.
- `adm1266_gpio_get_multiple`-style issue not present here, but bitmap bounds depend on `chan_rank_max * dimm_idx_max <= DIMM_NUMS_MAX`.
- A system with no DIMMs and a system early in memory training can initially look similar; the retry count separates those cases.

## Test/Build Signals
- Build with `CONFIG_SENSORS_PECI_DIMMTEMP` and `CONFIG_PECI_CPU` should produce `peci-dimmtemp`.
- Runtime validation should check delayed registration on early boot, correct labels for populated DIMMs, stable temp/max/crit reads, and graceful no-device behavior when no DIMMs are detected.
