# Research: sources/linux/drivers/hte/hte-tegra194.c

## Purpose
This file implements the NVIDIA Tegra194/Tegra234/Tegra264 Generic Timestamping Engine provider for the HTE framework. It maps GPIO or LIC lines to hardware timestamp lines, enables/disables line capture, drains timestamp FIFO interrupts, and pushes events to the generic HTE core.

## Important APIs/Data Structures
- Register macros define GTE control, timestamp high/low, source, previous/current capture values, command, status, and per-slice enable registers.
- `enum tegra_hte_type` distinguishes GPIO-backed AON providers from LIC interrupt providers.
- `struct tegra_hte_data` describes SoC/provider type, slice count, clock rate, nanosecond shift, and optional GPIO mapping tables.
- Mapping tables translate Tegra AON GPIO numbering into GTE slice/bit line IDs for T194/T234/T264 and legacy/DT GPIO numbering modes.
- `struct tegra_hte_soc` stores IRQ, threshold, saved config, per-slice state/locks, provider data, GPIO line data, HTE chip, GPIO device, and MMIO base.
- `g_ops` supplies HTE provider callbacks: request, release, enable, disable, and clock source info.

## Control Flow
- Platform probe selects provider data from OF compatible, reads optional `nvidia,slices` and `nvidia,int-threshold`, maps registers, requests the GTE IRQ, allocates slice state, and prepares an `hte_chip`.
- GPIO providers allocate per-line GPIO metadata and find the GPIO controller either by legacy label for Tegra194 AON or by `nvidia,gpio-controller` phandle.
- Probe registers the chip with the HTE core, initializes slice locks, enables the hardware with interrupt threshold, and registers a managed action to disable GTE on teardown.
- Consumer translation uses `tegra_hte_line_xlate()`: GPIO line data or OF args are mapped through the appropriate table; LIC lines use the line ID directly.
- Request/release for GPIO lines call `gpiod_enable_hw_timestamp_ns()` or `gpiod_disable_hw_timestamp_ns()` around common line enable/disable. LIC request/release only toggles the GTE line.
- IRQ handling drains FIFO entries while occupancy is nonzero, reads timestamp/source/previous/current capture registers, derives changed bits, computes line IDs, converts TSC ticks to nanoseconds by shifting, gets GPIO level when available, and calls `hte_push_ts_ns()`.
- Suspend saves global control and per-slice enable registers, marks slices suspended, and resume restores them and clears suspend flags.

## Dependencies
- Depends on HTE core APIs, platform/OF probing, MMIO accessors, IRQs, GPIO descriptor hardware timestamp APIs, GPIO device lookup, and system sleep PM helpers.
- Requires OF compatibles `nvidia,tegra194-gte-lic`, `nvidia,tegra194-gte-aon`, `nvidia,tegra234-gte-lic`, `nvidia,tegra234-gte-aon`, `nvidia,tegra264-gte-lic`, or `nvidia,tegra264-gte-aon`.
- GPIO providers require a discoverable GPIO controller and valid mapping tables for the SoC.

## Integration Points
- Registers as platform driver `tegra_hte`.
- Exposes an `hte_chip` to `hte.c`, which consumers address through `timestamps` phandles or GPIO line data.
- Pushes timestamp data into the generic HTE callback path through `hte_push_ts_ns()`.
- For GPIO lines, integrates with gpiolib's hardware timestamp enable/disable hooks.

## Risks
- GPIO mapping is SoC- and numbering-mode-specific; wrong map selection returns `-EINVAL` or timestamps the wrong hardware line.
- Common enable/disable rejects operations while a slice is marked suspended; consumers can see `-EBUSY` across suspend transitions.
- `tegra_hte_read_fifo()` may push one timestamp for each changed bit in a capture word with the same timestamp, so consumers must interpret per-line sequence and level carefully.
- The code checks `*xlated_id > gc->nlines`; an ID equal to `nlines` is still out of range for the core array, so boundary behavior needs scrutiny.
- GPIO level is `-1` for non-GPIO providers and for GPIO lines without saved descriptor data.

## Test/Build Signals
- Built with `CONFIG_HTE_TEGRA194`.
- Probe requires a valid MMIO resource, IRQ, provider-compatible data, and for GPIO providers a ready GPIO controller.
- Runtime signals include HTE chip registration, IRQ firing on timestamped lines, correct clock source info (`CLOCK_MONOTONIC` plus SoC rate), and restored slice enables after suspend/resume.
