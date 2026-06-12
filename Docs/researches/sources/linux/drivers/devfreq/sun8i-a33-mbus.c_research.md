# Research: sources/linux/drivers/devfreq/sun8i-a33-mbus.c

## Purpose
`sun8i-a33-mbus.c` is an Allwinner MBUS/DRAM devfreq driver that performs hardware-assisted DRAM frequency scaling, measures peak bandwidth through MBUS PMU counters, and drives the generic simple-ondemand governor using a generated in-memory OPP table.

## Important APIs/data structures
- `struct sun8i_a33_mbus_variant`: SoC limits for min/max DRAM divider and ODT threshold.
- `struct sun8i_a33_mbus`: driver state with DRAM/MBUS register windows, clocks, devfreq profile, PMU-derived bandwidth state, timing constants, and a dynamically sized frequency table.
- Key functions:
  - `sun8i_a33_mbus_set_dram_freq()`
  - `sun8i_a33_mbus_get_dram_status()`
  - `sun8i_a33_mbus_hw_init()`
  - `sun8i_a33_mbus_probe()`
- Module parameter:
  - `pmu_period` controls the bandwidth measurement window in microseconds.

## Control flow
- Probe selects variant data from the OF match, maps DRAM and MBUS register blocks, gets and rate-locks the relevant clocks, seeds simple-ondemand thresholds, and constructs a synthetic OPP table by dividing the DRAM parent rate across the variant’s divider range.
- `sun8i_a33_mbus_hw_init()` detects DRAM type, derives timing constants, records ODT configuration and bus width, programs MBUS timing so PMU units map to microseconds, and initializes nominal bandwidth tracking.
- The devfreq profile uses the generated frequency table and `simple_ondemand`.
- `sun8i_a33_mbus_get_dram_status()` reads the peak bandwidth counter for the measurement period, reports `busy_time` versus `nominal_bw`, then restarts the PMU counters.
- `sun8i_a33_mbus_set_dram_freq()` performs the actual dynamic frequency switch:
  - programs the DRAM clock rate
  - disables self-refresh and VTF temporarily
  - configures MDFS with buffered timing registers
  - updates refresh timing and ODT behavior based on the target frequency
  - triggers hardware MDFS and waits for completion
  - restores post-switch state and refreshes bandwidth baselines

## Dependencies
- Devfreq core, PM OPP APIs for dynamic OPP creation/removal, clock framework, MMIO polling, DT/property APIs.

## Integration points
- Uses the generic simple-ondemand governor with local PMU-derived status.
- Supplies its own synthetic OPPs instead of consuming a DT OPP table.
- Suspend/resume only manages the bus clock; device removal restores the initial DRAM rate.

## Risks
- The driver assumes exclusive control over DRAM and MBUS clock rates and locks both rates to keep PMU calculations valid.
- Dynamic OPP creation is derived from divider math, so a wrong parent clock assumption distorts the entire available-frequency model.
- MDFS sequencing directly manipulates DRAM controller registers; mistakes would affect memory stability, not only performance.

## Test/build signals
- Probe success depends on valid named resources (`dram`, `mbus`) and clock topology.
- Runtime signals include nonzero PMU bandwidth counts, generated `freq_table` entries, and successful restoration of the initial DRAM frequency on remove.
