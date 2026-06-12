# Research: sources/linux/sound/core/pcm_local.h

## Purpose

`pcm_local.h` is the private header for the ALSA PCM core implementation. It exposes internal helper declarations shared across PCM core source files and defines small inline helpers for stream availability, timer stubs, substream iteration, and conditional DMA buffer synchronization.

## Important APIs/Data Structures

- Declares the shared `snd_pcm_known_rates` constraint list.
- Declares interval math helpers: `snd_interval_mul()`, `snd_interval_div()`, `snd_interval_muldivk()`, and `snd_interval_mulkdiv()`.
- Declares internal PCM library functions: `snd_pcm_hw_constraint_mask()`, `pcm_lib_apply_appl_ptr()`, `snd_pcm_update_state()`, `snd_pcm_update_hw_ptr()`, and `snd_pcm_playback_silence()`.
- Defines `snd_pcm_avail()` and `snd_pcm_hw_avail()` inline wrappers that select playback or capture availability formulas from `runtime`.
- Declares PCM timer lifecycle functions when `CONFIG_SND_PCM_TIMER` is enabled and provides no-op stubs otherwise.
- Declares internal state/link helpers: `__snd_pcm_xrun()`, `snd_pcm_group_init()`, and `snd_pcm_sync_stop()`.
- Defines `PCM_RUNTIME_CHECK(sub)` and `for_each_pcm_substream(pcm, str, subs)`.
- Defines `snd_pcm_dma_buffer_sync()`, which calls `snd_dma_buffer_sync()` only when `runtime->info` advertises `SNDRV_PCM_INFO_EXPLICIT_SYNC`.

## Control Flow

This header does not own a runtime control flow; it provides the common calls used by the rest of the PCM core. Callers use `snd_pcm_avail()` and `snd_pcm_hw_avail()` in locked stream contexts to choose stream-direction-specific availability math. Timer functions resolve either to real functions from `pcm_timer.c` or to no-ops depending on build configuration. `for_each_pcm_substream()` normalizes two-stream traversal for memory management, suspend, and release paths.

## Dependencies

The header depends on ALSA PCM public structures and helper functions made available by the including compilation units. Its inline DMA sync helper depends on `snd_pcm_get_dma_buf()` and `snd_dma_buffer_sync()`. Timer declarations depend on `CONFIG_SND_PCM_TIMER`, and the runtime check macro depends on `snd_BUG_ON()`.

## Integration Points

- `pcm_lib.c` provides most declared interval, pointer, silence, state, and XRUN helpers.
- `pcm_native.c` provides group initialization and sync-stop handling, and uses the availability and timer helpers extensively.
- `pcm_memory.c` uses `for_each_pcm_substream()` and `PCM_RUNTIME_CHECK()` for allocation and release helpers.
- `pcm_timer.c` provides the timer functions behind the conditional declarations.
- Drivers do not normally include this header directly; it is an internal contract among ALSA core files.

## Risks

- The inline availability helpers assume a valid `runtime`; misuse before substream attachment or after detach can dereference invalid state.
- `PCM_RUNTIME_CHECK()` reports a bug condition but still leaves each caller responsible for returning a safe error path.
- `snd_pcm_dma_buffer_sync()` silently does nothing unless `SNDRV_PCM_INFO_EXPLICIT_SYNC` is set, so managed-buffer setup must correctly set that flag for non-coherent buffers.
- `for_each_pcm_substream()` traverses current PCM lists without locking by itself; callers must serialize open/release or device teardown as needed.

## Test/Build Signals

Build signals are mostly compile-time: all PCM core files should compile with `CONFIG_SND_PCM_TIMER` both enabled and disabled, and explicit-sync users should compile with the DMA sync APIs visible. Runtime evidence comes indirectly from successful buffer allocation/free traversal, timer creation and teardown, period elapsed handling, and DMA sync behavior on devices that set `SNDRV_PCM_INFO_EXPLICIT_SYNC`.
