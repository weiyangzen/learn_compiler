# Research: sources/linux/drivers/accessibility/speakup/synth.c

## Purpose
This file is the core Speakup synthesizer runtime. It owns the global active synthesizer pointer, the registered synthesizer list, the shared `speakup_info` state, buffered output helpers, and the initialization/release path for individual `spk_synth` backends. It is the glue layer between higher-level Speakup text production and low-level synth `io_ops`.

## Important APIs/Data Structures
`struct spk_synth *synth` is the current device. `LIST_HEAD(synths)` tracks all registered synth drivers. `struct speakup_info_t speakup_info` exposes the global spinlock plus the `flushing` flag. Exported helpers include `spk_do_catch_up()`, `spk_do_catch_up_unicode()`, `spk_synth_flush()`, `spk_synth_is_alive_nop()`, `spk_synth_is_alive_restart()`, `synth_printf()`, `synth_putwc*()`, `synth_request_region()`, `synth_release_region()`, `synth_add()`, `synth_remove()`, and `synth_current()`. `synth_time_vars[]` defines delay/trigger/jiffy/full/flush timing controls.

## Control Flow
The main transmit path is `_spk_do_catch_up()`: it reads timing vars, drains the synth buffer under `speakup_info.spinlock`, handles flush requests, converts newline to `procspeech`, writes through `io_ops`, and rate-limits on full-device conditions or periodic space boundaries. `synth_write()` and `synth_writeu()` append buffered output and call `synth_start()`, which arms a timer that wakes the Speakup worker thread. `synth_init()` finds a named backend in `synths` and delegates to `do_synth_init()`. That routine tears down any previous synth, probes the new one, seeds runtime vars from backend defaults, sends init strings, registers backend vars, creates sysfs attributes, and wakes the worker thread. `synth_release()` performs the inverse cleanup.

## Dependencies
The file depends heavily on Speakup-private headers (`spk_priv.h`, `speakup.h`, `serialio.h`) plus synth buffer helpers, the global `spk_mutex`, the worker wait queue from `thread.c`, sysfs groups, timers, kernel threads, and generic resource management for I/O port ownership.

## Integration Points
Backend synth drivers provide `probe`, `release`, optional `catch_up`, `get_index`, `synth_adjust`, sysfs attributes, and `io_ops`. `thread.c` wakes and calls `synth->catch_up()`. `varhandlers.c` supplies timing and synth-variable registration. Any code that emits speech uses `synth_printf()`/`synth_putws*()`.

## Risks
Global mutable state means lock ordering matters: `spk_mutex` and `speakup_info.spinlock` protect different scopes, and misuse can race against the worker thread. UTF-8 handling in `synth_writeu()` silently drops invalid/incomplete sequences. `do_synth_init()` can return after sysfs creation failure with partial setup work already performed. Restart logic assumes `wait_for_xmitr()` is a reliable liveness probe.

## Test/Build Signals
This file exports many GPL symbols, so downstream Speakup synth modules depend on it at link/runtime. Build-time signals are the required Speakup private headers and the backend `struct spk_synth` contract. Runtime verification points are successful probe/init strings, sysfs attribute creation, timer wakeups, flush behavior, and correct catch-up under both Latin-1 and Unicode paths.
