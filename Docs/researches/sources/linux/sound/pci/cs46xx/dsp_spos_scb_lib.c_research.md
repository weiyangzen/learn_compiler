# Research: sources/linux/sound/pci/cs46xx/dsp_spos_scb_lib.c

## Purpose

`dsp_spos_scb_lib.c` builds and manages CS46xx DSP stream-control-block (SCB) graphs for playback, capture, sample-rate conversion, mixer routing, and S/PDIF output. It is the higher-level SCB construction library used by the CS46xx SPOS layer after firmware symbols and DSP memory regions are available.

## Important APIs and Data Structures

- `struct dsp_scb_descriptor` is the central graph node: each SCB has DSP address, task symbol, parent, sublist, sibling, refcount, proc entry, and lifecycle state.
- `struct dsp_spos_instance` owns SCB arrays, symbol table, special SCBs such as `the_null_scb`, mixer SCBs, S/PDIF SCBs, PCM channel descriptors, and cached firmware symbols.
- `cs46xx_dsp_create_generic_scb()` and `_dsp_create_generic_scb()` fill the firmware task pointer, create the descriptor, link it into a parent SCB, update DSP RAM, and optionally register proc diagnostics.
- SCB constructors include timing master, codec input/output, PCM reader, SRC task, async S/PDIF transmit/receive, PCM serial input, SPIO write, and snoop variants.
- PCM runtime APIs include `cs46xx_dsp_create_pcm_channel()`, `cs46xx_dsp_destroy_pcm_channel()`, `cs46xx_dsp_pcm_link()`, `cs46xx_dsp_pcm_unlink()`, and period setters.
- S/PDIF APIs include `cs46xx_dsp_enable_spdif_out()`, `cs46xx_dsp_disable_spdif_out()`, `cs46xx_iec958_pre_open()`, and `cs46xx_iec958_post_close()`.

## Control Flow

SCB creation starts with a caller-specific constructor that initializes a C struct matching DSP parameter RAM layout. The generic path resolves a firmware task symbol, creates an SCB descriptor at a fixed DSP address, initializes its null child/sibling links, attaches it to the requested parent list or sibling chain, and writes the affected parent and child SCBs back to DSP memory under `chip->reg_lock`.

PCM playback creation selects a target mixer SCB from the ALSA channel type, reuses an existing SRC SCB for the same sample rate and mixer when possible, otherwise allocates a free SRC slot, then creates a PCM reader SCB for the host DMA stream. Link and unlink operations splice the PCM reader under the SRC SCB at runtime. Destruction decrements SRC refcounts and removes the SRC only when no PCM reader uses it.

S/PDIF enable and IEC958 open paths temporarily alter the master mixer graph, create async transmit and serial-input SCBs, program channel status through DSP accessors, and tear the graph back down on close or disable.

## Dependencies

This file depends on CS46xx core state from `cs46xx.h`, low-level DSP memory helpers from `cs46xx_lib.h`, firmware symbol lookup and SCB allocation/update helpers from `dsp_spos.h`, and SCB layout constants from CS46xx DSP type headers included through those headers. It also depends on ALSA proc support when `CONFIG_SND_PROC_FS` is enabled and on PM-only saved SCB data when `CONFIG_PM_SLEEP` is enabled.

## Integration Points

The file is called by CS46xx PCM, mixer, and S/PDIF setup paths to construct the DSP processing topology. It writes DSP parameter/sample memory through `snd_cs46xx_poke()`, `cs46xx_poke_via_dsp()`, direct MMIO remaps, and `cs46xx_dsp_spos_update_scb()`. Proc registration exposes per-SCB diagnostic dumps under the card DSP proc directory. S/PDIF state integrates with hardware enable/disable helpers and IEC958 ALSA open/close sequencing.

## Risks

SCB graph integrity depends on parent, sublist, and next pointers staying synchronized in host descriptors and DSP RAM. A failed constructor after partial parent linking can leave dangling DSP graph state if cleanup is not performed by the caller. Fixed DSP memory addresses and hard-coded buffer tables create collision risk if firmware layout changes. SRC reuse relies on refcounts and sample-rate matching. The source snapshot also contains visible duplicated tokens/braces in several constructor blocks, which is a direct build-risk signal in this subset.

## Test and Build Signals

Build coverage requires compiling the CS46xx driver with this file and its DSP headers. Useful runtime signals are successful card initialization, creation/destruction of PCM streams at multiple rates, proc SCB dumps that show coherent parent/sublist/next links, clean link/unlink without `snd_BUG_ON()`, and S/PDIF enable/open/close cycles that leave `asynch_tx_scb` and `spdif_pcm_input_scb` in the expected state.
