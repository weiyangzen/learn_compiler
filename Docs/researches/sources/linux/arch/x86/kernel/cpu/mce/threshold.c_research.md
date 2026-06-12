# Research: sources/linux/arch/x86/kernel/cpu/mce/threshold.c

## Purpose
This file contains common corrected-error threshold interrupt support and CMCI storm tracking for the MCE subsystem. It provides the generic threshold APIC vector, stores firmware threshold policy from APEI HEST, and tracks per-bank corrected-error storms to switch between interrupt and poll-heavy handling.

## Important APIs/data structures
- `mce_save_apei_thr_limit()` / `mce_get_apei_thr_limit()`: firmware threshold limit storage.
- `mce_threshold_vector`: pluggable callback invoked by the threshold APIC vector.
- `DEFINE_IDTENTRY_SYSVEC(sysvec_threshold)`: common threshold interrupt entry.
- Per-CPU `storm_desc` of type `struct mca_storm_desc`.
- Storm helpers: `mce_inherit_storm()`, `mce_get_storm_mode()`, `mce_set_storm_mode()`, `cmci_storm_begin()`, `cmci_storm_end()`, `mce_track_storm()`.

## Control flow
The APIC threshold vector defaults to `default_threshold_interrupt()`, which only logs an error, but vendor code such as Intel CMCI or AMD thresholding replaces `mce_threshold_vector` with a real handler. `sysvec_threshold` wraps that callback with tracing, IRQ stats, and EOI handling.

Storm tracking is updated from poll/interrupt paths by `mce_track_storm()`. It maintains a shifted history bitmask per bank where each bit represents a recent corrected-error observation. If enough corrected errors accumulate (`STORM_BEGIN_THRESHOLD`), the bank enters storm mode: the vendor-specific handler is notified through `mce_handle_storm()`, the bank is marked for polling, and the per-CPU timer is kicked to one-second cadence. Once the history indicates a long enough quiet period, `cmci_storm_end()` exits storm mode and polling relaxes again.

## Dependencies
- APIC vector/tracing infrastructure.
- Shared MCE state and vendor storm hooks from `internal.h`.
- Timer coordination through `mce_timer_kick()` in `core.c`.

## Integration points
- Intel and AMD backends use the common threshold vector and storm hooks to adjust CMCI or threshold behavior.
- `core.c` polling invokes `mce_track_storm()` for corrected-error observations.
- APEI/HEST can store corrected-error threshold policy via `mce_save_apei_thr_limit()`.

## Risks
- Storm-mode transitions are intended to protect the system from interrupt floods; wrong history accounting can either flood the CPU or suppress useful corrected-error telemetry for too long.
- The vendor dispatch inside `mce_handle_storm()` assumes supported vendors are aligned with the build configuration and boot CPU vendor.

## Test/build signals
- Build signals: compiled only with `CONFIG_X86_MCE_THRESHOLD`.
- Runtime signals: threshold interrupt traces, `CMCI storm detected/subsided` console messages, and changed polling cadence during corrected-error bursts.
