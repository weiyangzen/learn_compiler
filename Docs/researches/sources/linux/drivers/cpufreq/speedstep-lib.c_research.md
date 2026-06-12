# Research: sources/linux/drivers/cpufreq/speedstep-lib.c

## Purpose
This file is the shared detection/probing library for several legacy Intel SpeedStep CPUFreq drivers. It centralizes CPU-type identification, current-frequency measurement, and two-state low/high discovery logic.

## Important APIs/Data Structures
- `speedstep_get_frequency()` is the exported per-processor frequency reader.
- `speedstep_detect_processor()` is the exported CPU classifier that maps raw CPUID/MSR characteristics into `enum speedstep_processor`.
- `speedstep_get_freqs()` is the exported helper that toggles low/high states through a caller-supplied callback and measures both frequencies plus optional transition latency.
- Internal helpers such as `pentium3_get_frequency()`, `pentiumM_get_frequency()`, `pentium_core_get_frequency()`, and `pentium4_get_frequency()` implement model-specific decoding.
- `relaxed_check` is an optional module parameter used to weaken some capability checks.

## Control Flow
- Callers first use `speedstep_detect_processor()` during driver init to decide whether the platform matches a supported legacy Intel CPU.
- Runtime `.get` paths call `speedstep_get_frequency()`; it dispatches to the correct low-level decoder based on the enum.
- Driver init paths can call `speedstep_get_freqs()` with a hardware-specific `set_state()` callback. That helper snapshots the current speed, forces low, measures low, forces high, measures high, optionally computes latency, and restores the previous state.

## Dependencies
- x86 CPUID, TSC, and MSR helpers from `<asm/msr.h>` and `<asm/tsc.h>`.
- CPUFreq only indirectly; the library returns kHz values and latency numbers but does not register drivers itself.
- Exported interfaces consumed by `speedstep-ich.c` and `speedstep-smi.c`.

## Integration Points
- Provides the shared ABI declared in `speedstep-lib.h`.
- Uses `EXPORT_SYMBOL_GPL()` on the main helpers so out-of-file SpeedStep drivers can link against them.
- Converts raw CPU/platform behavior into the low/high abstractions used by older binary SpeedStep drivers.

## Risks
- Processor detection is heuristic and heavily tied to specific historical steppings, model strings, and MSR bit layouts.
- `speedstep_get_freqs()` temporarily changes performance state during probing; the supplied callback must be safe with interrupts/preemption constraints.
- Transition latency measurements are normalized and clamped, which is pragmatic but not exact hardware characterization.

## Test/Build Signals
- Built as the common library for Intel SpeedStep v1/v2 support.
- Useful runtime signals are successful processor classification and non-zero low/high frequency discovery.
- Error signals include `0` processor detection, `-EIO` from invalid speed readings, and `-ENODEV` when toggling fails to produce distinct low/high states.
