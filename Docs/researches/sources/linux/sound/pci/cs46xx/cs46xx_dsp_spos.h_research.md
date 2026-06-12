# Research: sources/linux/sound/pci/cs46xx/cs46xx_dsp_spos.h

## Purpose

This header defines the host-side metadata model for the CS46xx DSP SP OS loader and runtime graph. It names firmware symbol/segment types, DSP channel identifiers, SPDIF status bits, and the descriptor structures used to track loaded modules, symbols, SCBs, task trees, PCM channel slots, and global DSP state.

## Important APIs/Data Structures

- Symbol and segment constants define firmware object classes: `SYMBOL_*` and `SEGTYPE_SP_*`.
- Size constants such as `DSP_MAX_TASK_NAME`, `DSP_MAX_SYMBOL_NAME`, `DSP_MAX_PCM_CHANNELS`, and `DSP_MAX_SRC_NR` bound fixed descriptor arrays in `struct dsp_spos_instance`.
- `struct dsp_symbol_entry` records a firmware symbol address, name, type, owning module, and deletion state.
- `struct dsp_module_desc` groups a module name, symbol table, segment array, overlay/load addresses, and fixup count.
- `struct dsp_scb_descriptor` is the host tracker for one DSP SCB, including DSP address, raw data, next/sublist/parent pointers, associated task/symbols, proc entry, reference count, volume state, and deletion/update flags.
- `struct dsp_pcm_channel_descriptor` maps an ALSA PCM channel to DSP SRC, PCM reader, and mixer SCBs plus sample-rate and unlink state.
- `struct dsp_spos_instance` is the central runtime state for all loaded modules, code shadow, mixer SCBs, PCM channels, cached symbols, proc entries, SPDIF state, capture sources, and async SPDIF objects.

## Control Flow

The header only declares state. Runtime flow is driven by `dsp_spos.c`: create a `dsp_spos_instance`, load firmware modules into its module/symbol/code tables, create task/SCB descriptors, update links when PCM and SPDIF paths are enabled, and destroy or resume state on teardown or power management events.

## Dependencies

It includes `cs46xx_dsp_scb_types.h` and `cs46xx_dsp_task_types.h` because descriptors refer to SCB and task-tree layouts. It also references ALSA types such as `struct snd_card` and `struct snd_info_entry`, and it is included by `cs46xx_lib.h`, `dsp_spos.h`, `dsp_spos.c`, and `cs46xx_lib.c` through the CS46xx driver include chain.

## Integration Points

`cs46xx_lib.c` stores the instance in `chip->dsp_spos_instance` and uses descriptor state from ALSA PCM, mixer, SPDIF, proc, suspend, and free paths. `dsp_spos.c` owns most mutations: module loading, symbol lookup, SCB creation/removal/linking via helper functions declared in `cs46xx_lib.h`, volume updates, SPDIF setup, and resume restoration.

## Risks

- The fixed maximum arrays can reject new modules, SCBs, symbols, tasks, or PCM channels with `-ENOMEM` or `-EIO`.
- Many descriptors contain raw pointers into fixed arrays; deletion/reuse paths must keep parent, next, sublist, and proc references coherent.
- `dsp_spos_instance` mixes long-lived firmware state with runtime controls, so locking via `chip->spos_mutex` is important whenever PCM/mixer/proc/resume paths mutate it.
- SPDIF status flags are split between output hardware state, playback-open state, and input-control state; inconsistent updates can leave hardware enabled after logical shutdown.

## Test/Build Signals

Compile coverage comes from `CONFIG_SND_CS46XX_NEW_DSP`; non-new-DSP builds largely bypass this state. Runtime signals include successful loading of all module descriptors, successful `cs46xx_dsp_scb_and_task_init()`, creation and deletion of PCM channels without stale descriptors, working mixer controls for DAC/SPDIF/capture, and successful suspend/resume when `CONFIG_PM_SLEEP` is enabled.
