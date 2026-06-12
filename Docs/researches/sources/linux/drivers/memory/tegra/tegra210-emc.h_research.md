# Research: sources/linux/drivers/memory/tegra/tegra210-emc.h

## Purpose
This header defines the Tegra210 External Memory Controller (EMC) register map, timing-table shapes, runtime state, and helper prototypes used by the Tegra210 EMC implementation. It is the contract between the Tegra210 EMC core, timing tables, and clock-change sequence code.

## Important APIs and Data Structures
- Register definitions cover EMC timing, refresh, mode-register, auto-calibration, pad macro, CCFIFO, training, and DRAM-clktree controls.
- `struct tegra210_emc_timing` is the central timing-table record. It stores DVFS metadata, register arrays, per-channel trim/vref data, mode-register values, calibration fields, latency, and training state.
- `struct tegra210_emc` stores the active controller state: memory-controller pointer, device and clock, nominal/derated timing tables, selected timing, register windows, channel windows, refresh/training timers, debugfs state, and the Tegra clock provider.
- `struct tegra210_emc_table_register_offsets` maps timing-table array indices to hardware offsets, including shared, MC, latency-scaling, and per-channel registers.
- `struct tegra210_emc_sequence` abstracts revision-specific clock-change and periodic-compensation sequences.
- Inline helpers `emc_writel`, `emc_readl`, `emc_channel_writel`, `emc_channel_readl`, and `ccfifo_writel` centralize relaxed MMIO access.
- Exported prototypes include refresh changes, timing lookup/adjustment, clock-change execution, DLL control, power ramping, compensation, and periodic training support.

## Control Flow
This file does not implement the full EMC state machine, but it shapes how other Tegra210 EMC files execute it. Runtime code loads `struct tegra210_emc_timing` entries, selects a `struct tegra210_emc_sequence`, uses the inline MMIO helpers to program registers, and calls the declared helpers for timing update, DLL state changes, refresh derating, and periodic compensation.

## Dependencies
- Includes Linux clock, Tegra clock, I/O, and platform-device headers.
- Depends on Tegra memory-controller definitions through `struct tegra_mc`.
- Uses kernel bit macros and relaxed MMIO helpers.
- The sequence symbol `tegra210_emc_r21021` is declared as an external implementation from the Tegra210 EMC sequence source.

## Integration Points
- Tegra210 EMC timing-table files must match the fixed array sizes and enums in this header.
- The EMC core uses `struct tegra210_clk_emc_provider` to integrate EMC rate changes with the Tegra clock framework.
- Memory-controller code is referenced through `emc->mc` and through burst MC registers in timing tables.
- Debugfs state is embedded in `struct tegra210_emc` for runtime inspection/control by the implementation.

## Risks
- Timing-table array sizes are fixed; mismatches between table data and enum/register offset ordering can silently program wrong EMC registers.
- Many register fields are low-level DRAM controls, so incorrect values can destabilize memory during DVFS, refresh changes, or resume.
- `ccfifo_writel` depends on stall/delay encoding and relaxed write ordering; callers must sequence writes carefully.
- The header exposes many helper prototypes with hardware-state assumptions not visible at the declaration site.

## Test and Build Signals
- Compile coverage comes from building the Tegra memory driver files that include this header.
- Useful runtime signals are successful EMC clock transitions, absence of timing-update timeouts, stable refresh/training timers, and no memory-controller fault reports.
- Static review should check timing-table sizes against `BURST_REGS_SIZE`, `TRIM_REGS_SIZE`, `BURST_MC_REGS_SIZE`, and per-channel sizes.
