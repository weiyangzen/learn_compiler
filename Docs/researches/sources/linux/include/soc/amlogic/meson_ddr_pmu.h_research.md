# Research: sources/linux/include/soc/amlogic/meson_ddr_pmu.h

## Purpose
Declares the common interface and data model for Amlogic Meson DDR performance monitoring. It abstracts DDR controller bandwidth counters and hardware-specific operations for PMU driver creation and removal.

## Important APIs/Data Structures
Key data structures are `struct dmc_counter`, which stores aggregate request/idle/16-bit counters and per-channel counters; `struct dmc_hw_info`, which supplies hardware callbacks for enable, disable, AXI filtering, IRQ handling, and counter retrieval plus channel/controller metadata; and `struct dmc_info`, which binds register mappings, timer values, PLL registers, IRQ number, and hardware description. Public functions are `meson_ddr_pmu_create()` and `meson_ddr_pmu_remove()`.

## Control Flow
A platform driver provides a `platform_device`, selects SoC-specific `dmc_hw_info`, maps DDR and PLL registers into `dmc_info`, and calls create. PMU enable paths invoke the hardware callbacks, optionally bind AXI IDs to monitor channels, gather counters from interrupt or polling paths, and remove tears the PMU registration down.

## Dependencies
Depends on Linux platform-device and MMIO concepts, though this header relies on existing declarations for `struct platform_device` and `void __iomem`. Counter fields use fixed-width `u64` storage.

## Integration Points
Integrates SoC-specific DDR monitor register programming with the generic perf/PMU-facing Meson DDR driver. `fmt_attr` and `capability` allow hardware variants to expose different event formats and capabilities without changing the common PMU flow.

## Risks
The fixed `MAX_CHANNEL_NUM` array requires hardware channel counts to stay within eight entries. Callback implementations must agree on counter semantics, IRQ clearing, and timer behavior. Incorrect AXI filter programming can attribute bandwidth to the wrong master or channel.

## Test/Build Signals
Build signals are successful Meson DDR PMU driver compilation for supported Amlogic SoCs. Runtime signals include PMU device creation, event format attributes appearing, interrupts or reads updating counters, channel filtering behaving as requested, and clean removal without stale IRQ or MMIO use.
