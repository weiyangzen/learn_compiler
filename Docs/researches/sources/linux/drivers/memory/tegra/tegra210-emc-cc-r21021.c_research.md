# Research: sources/linux/drivers/memory/tegra/tegra210-emc-cc-r21021.c

## Purpose

This file implements the Tegra210 EMC clock-change sequence for timing-table revision `0x7`, represented by the exported `tegra210_emc_r21021` sequence. It contains the hardware-specific DVFS transition choreography, periodic compensation path, moving-average handling for DRAM clock-tree delay, DLL/autocal sequencing, ZQ calibration decisions, pad power ramps, MR command handling, and final timing update steps.

## Important APIs/data structures

- `tegra210_emc_r21021` is the exported `struct tegra210_emc_sequence` with `.revision = 0x7`, `.set_clock`, and `.periodic_compensation`.
- PTFV index macros define positions in each timing table's `ptfv_list` for DQS oscillator moving averages, sample count, moving-average weight, and configuration flags.
- `tegra210_emc_compare_update_delay()` compares measured clock-tree delay against `current_dram_clktree` using the table margin.
- `tegra210_emc_get_clktree_delay()` starts periodic compensation, waits for oscillator capture, reads DQSOSC values via MRR18/MRR19, and computes per-channel/device/unit delays.
- `periodic_compensation_handler()` either seeds or updates exponential moving averages and reports whether compensation is needed.
- `tegra210_emc_r21021_periodic_compensation()` performs runtime periodic training and writes compensated trim registers when drift exceeds margin.
- `tegra210_emc_r21021_set_clock()` is the long DVFS clock-change sequence used by the core driver.

## Control flow

For periodic compensation, the sequence disables power optimizations and DLL state as needed, waits for DRAM to leave powerdown/self-refresh, adjusts update behavior, collects oscillator-based delay samples, writes compensated trim values when drift crosses the margin, restores EMC configuration, applies a timing update, and re-enables the DLL. For DVFS clock changes, `tegra210_emc_r21021_set_clock()` selects the source and destination timing tables, detects DRAM type and mode details, computes clock periods and timing waits, optionally performs prelock and compensation, emits ordered register writes through direct MMIO and the clock-change FIFO, calls the common clock-change helper, restores training/autocal/DLL settings, and leaves the controller on the requested timing.

## Dependencies

The file depends on Linux kernel, I/O, clock, delay, and OF helpers, Tegra MC declarations, and the local `tegra210-emc.h` and `tegra210-mc.h` register definitions. It calls helpers implemented in the Tegra210 EMC core file, including MRR reads, timing update, DLL enable/disable/prelock, power ramp helpers, compensation calculation, timing lookup, update waiting, and clock-change execution.

## Integration points

The core Tegra210 EMC driver selects this sequence when the reserved timing table revision matches `0x7`. The sequence manipulates the same `struct tegra210_emc` state used by the core: `last`, `next`, channel count, device count, timing arrays, trim registers, DRAM type, and spinlock-protected clock transitions. Periodic training is scheduled by the core timer but executes the `.periodic_compensation` callback exported here. The sequence also depends on the Tegra210 clock driver through common helpers that update EMC and DLL clock settings.

## Risks

This is highly timing-sensitive hardware code with many magic constants and ordered register operations. Moving-average data in `ptfv_list` must match the table layout exactly. Clock-tree compensation depends on valid MRR data and populated-channel detection; bad reads can produce wrong trim adjustments. The sequence makes assumptions about LPDDR2, LPDDR3, LPDDR4, DDR3, ZQ calibration, and DLL behavior, so changes must be tested across memory types. The long function has many branch-dependent waits and FIFO writes, making partial build-only validation insufficient.

## Test/build signals

Build requires the Tegra210 EMC core and register headers to provide all referenced helpers, offsets, masks, and constants. Runtime signals include successful selection of revision `0x7`, stable rate changes across every timing-table entry, no clock-change completion warnings, periodic training timer activity when `periodic_training` is set, and absence of DRAM data corruption under stress. Temperature-driven refresh changes and suspend/resume should be tested because they can trigger adjacent timing and compensation paths.
