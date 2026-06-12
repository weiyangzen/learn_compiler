# Research: sources/linux/drivers/cpufreq/gx-suspmod.c

## Purpose
This file implements a cpufreq driver for Cyrix MediaGX and National Semiconductor Geode GX processors by using chipset suspend-modulation ratios rather than true clock-generator frequency switching.

## Important APIs/Data Structures
- `struct gxfreq_params` stores suspend-modulation ON/OFF counters, saved chipset register values, and the PCI companion device pointer.
- Global state includes `gx_params`, `stock_freq`, module parameters `pci_busclk` and `max_duration`, and the multiplier lookup `gx_freq_mult[]`.
- `gx_suspmod_driver` is the cpufreq driver, using a custom `verify`, legacy `target`, `get`, and `init`.
- Transition signaling uses `struct cpufreq_freqs` plus explicit calls to `cpufreq_freq_transition_begin()`/`end()`.

## Control Flow
- `cpufreq_gx_init()` locates a supported companion PCI device, sanitizes `max_duration`, snapshots relevant PCI configuration registers, and registers the cpufreq driver.
- `cpufreq_gx_cpu_init()` calculates `stock_freq` from the PCI bus clock or `cpu_khz`, then seeds policy min/max and cpuinfo bounds based on suspend-modulation limits.
- Frequency requests go through `cpufreq_gx_target()`, which repeatedly adjusts the requested kHz into the nearest legal ratio within policy min/max, then calls `gx_set_cpuspeed()`.
- `gx_set_cpuspeed()` computes effective frequency ratios with `gx_validate_speed()`, emits cpufreq transition notifications, writes modulation counters and control bits to PCI config space with interrupts disabled, updates cached chipset state, and completes the transition.
- `gx_get_cpuspeed()` reconstructs the effective frequency from the saved suspend-modulation counters or returns `stock_freq` when modulation is disabled.
- Module exit unregisters the driver, releases the PCI device, and frees `gx_params`.

## Dependencies
- Depends on PCI configuration space access, x86 Cyrix CPU helpers, the cpufreq core, and legacy `->target`-style cpufreq drivers.
- Assumes the companion chipset exposes the documented suspend-modulation registers and timing semantics.

## Integration Points
- Registers as `"gx-suspmod"` with `CPUFREQ_NO_AUTO_DYNAMIC_SWITCHING`, which prevents demand-based governors from being selected.
- Uses the cpufreq core's explicit transition begin/end API rather than relying on the core's table-based notification wrappers.
- Policy verification is custom because the effective supported frequencies are derived ratios, not a discrete published table.

## Risks
- Suspend modulation changes effective performance by inserting idle windows; it is not true frequency scaling, so latency-sensitive workloads may behave unexpectedly even when the effective kHz looks valid.
- Chipset register writes are model/revision-sensitive, especially around `SUSCFG` power-save bits for different CS55x0 revisions.
- Frequency approximation depends on integer ratio search in `gx_validate_speed()`. Policy requests can map to nearby but not exact effective speeds.
- The driver is CPU0-only and uses legacy assumptions about bus clock detection and policy shape.

## Test/Build Signals
- Build success requires PCI, x86, and cpufreq support for the legacy target callback.
- Runtime signals include supported-chipset detection, sane min/max policy bounds, and transition traces/stats emitted via explicit begin/end notifications.
- Good regressions include varying `max_duration`, full-speed disable/enable behavior, and effective-frequency readback after modulation changes.
