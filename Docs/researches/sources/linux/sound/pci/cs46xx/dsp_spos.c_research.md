# Research: sources/linux/sound/pci/cs46xx/dsp_spos.c

## Purpose

This file implements the CS46xx new-DSP SPOS layer: firmware module loading into DSP memory, code relocation, symbol-table management, DSP instance lifecycle, proc diagnostics, SCB/task-tree mapping, the base audio DSP graph, SPDIF input/output control, capture-source graph changes, indirect SP register writes, volume updates, and DSP resume restoration.

## Important APIs/Data Structures

- `wide_opcodes[]` and `shadow_and_reallocate_code()` identify wide DSP branch/call instructions and relocate code addresses when modules are loaded at nonzero overlays.
- `cs46xx_dsp_spos_create()` and `cs46xx_dsp_spos_destroy()` allocate and free `struct dsp_spos_instance`, symbol storage, code shadow, module slots, SCB proc entries, and saved SCB data.
- `cs46xx_dsp_load_module()` downloads parameter/sample/code segments, clears BA1 memory on first module load, adds relocated symbols, shadows relocated code, and records module metadata.
- `cs46xx_dsp_lookup_symbol()` resolves firmware symbols by name and type.
- `_map_scb()`, `_map_task_tree()`, `cs46xx_dsp_create_scb()`, and `cs46xx_dsp_create_task_tree()` register host descriptors and write blocks into DSP parameter memory.
- `cs46xx_dsp_scb_and_task_init()` creates the SPOS control block, foreground/background task headers, null SCB, timing/codec/mixer/writeback/SRC/snoop/SPIO SCBs, record mixer, rear/center-LFE routes, and async SPDIF setup.
- Runtime controls include `cs46xx_dsp_enable_spdif_hw()`, `cs46xx_dsp_enable_spdif_in()`, `cs46xx_dsp_disable_spdif_in()`, `cs46xx_dsp_enable_pcm_capture()`, `cs46xx_dsp_disable_pcm_capture()`, `cs46xx_dsp_enable_adc_capture()`, `cs46xx_dsp_disable_adc_capture()`, `cs46xx_poke_via_dsp()`, `cs46xx_dsp_set_dac_volume()`, and `cs46xx_dsp_set_iec958_volume()`.
- `cs46xx_dsp_resume()` rebuilds DSP memory from saved module, task, SCB, link, volume, and SPDIF state.

## Control Flow

The normal flow starts after `cs46xx_lib.c` has allocated `chip->dsp_spos_instance`. Firmware modules are loaded one by one through `cs46xx_dsp_load_module()`, which downloads non-code data, relocates/shadows code, downloads code, and stores module descriptors. `cs46xx_dsp_scb_and_task_init()` then looks up required firmware symbols, writes the SPOS control/task blocks, constructs the static SCB graph, configures AC97 slot routing, initializes async SPDIF SCBs, and enables async serial master mode.

At runtime, PCM setup in `cs46xx_lib.c` uses SCB helper functions declared in `cs46xx_lib.h` to add per-channel PCM reader/SRC/mixer nodes. Mixer controls call into this file to enable or disable SPDIF and capture sources, usually under `chip->spos_mutex`. SPDIF input creates an async foreground receiver under the SPDIF SRC, links the SRC, unmutes it, and updates status; disabling removes the receiver and unlinks the SRC. SPIO writes program a special SCB and poll for task completion.

## Dependencies

The file depends on Linux I/O, delay, PM, allocation, vmalloc, mutex, and ALSA core/control/info/asoundef headers. Local dependencies are `cs46xx.h`, `cs46xx_lib.h`, and `dsp_spos.h`. It relies on firmware module descriptors supplied by `cs46xx_lib.c`, MMIO/download helpers from `cs46xx_lib.h`, SCB construction functions implemented elsewhere in the CS46xx subset, and constants/structures from the DSP headers.

## Integration Points

`cs46xx_lib.c` calls this file during DSP startup, PCM/mixer callbacks, proc setup/teardown, and resume. Procfs integration creates diagnostic entries for symbols, modules, parameter memory, sample buffers, task trees, and SCB graph state. Hardware integration happens through BA1 parameter/sample/code memory writes, BA0 AC97/ASER slot control, and indirect SP-only register writes via `SPIOWriteSCB`.

## Risks

- Code relocation is specialized to known wide opcodes and overlay semantics; missed instruction forms or wrong overlay addresses can produce invalid DSP jumps.
- Symbol and SCB tables use fixed limits and manual deletion/reuse, so leaks or stale links can exhaust descriptors or corrupt the graph.
- `cs46xx_dsp_scb_and_task_init()` depends on required firmware symbol names; missing or renamed symbols abort setup.
- Many SCB initializers contain magic addresses, FIFO pointers, modulo values, and status/control constants that are hard to validate without hardware.
- Concurrency requires correct use of `spos_mutex` and sometimes `reg_lock`; proc, PCM, mixer, and resume paths all inspect or mutate shared DSP descriptors.
- SPDIF input support is explicitly limited to 48 kHz and has comments about magic countdown values and historical synchronization issues.

## Test/Build Signals

Build with `CONFIG_SND_CS46XX_NEW_DSP`, `CONFIG_SND_PROC_FS`, and `CONFIG_PM_SLEEP` to cover most code. Runtime signals include successful loading of all firmware modules, nonnegative relocation counts, no missing-symbol errors, successful SCB/task initialization, working front/rear/center-LFE/IEC958 playback paths, toggling SPDIF and capture mixer controls, useful DSP proc dumps, successful `cs46xx_poke_via_dsp()` polling, and resume restoring audio and SPDIF state.
