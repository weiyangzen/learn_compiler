# Research: sources/linux/sound/pci/cs46xx/cs46xx_dsp_scb_types.h

## Purpose

This header describes the Cirrus CS46xx DSP stream control block (SCB) memory layouts that the host driver writes into DSP parameter memory. The comments indicate the definitions are derived from Cirrus SP OS listing documentation, so the file is primarily a binary contract between host-side C structures and firmware-side task code rather than normal in-kernel business logic.

## Important APIs/Data Structures

- `___DSP_DUAL_16BIT_ALLOC(a, b)` declares paired 16-bit fields in endian-correct order. This is central because many DSP words pack two host-visible 16-bit values into one 32-bit DSP word.
- `struct dsp_basic_dma_req` and `struct dsp_scatter_gather_ext` model the basic and scatter/gather DMA requestor words embedded at the front of generic SCBs.
- `struct dsp_volume_control` stores left/right target and current volume words.
- `struct dsp_generic_scb` is the common 16-dword SCB shape: DMA requestor data, next/sublist links, entry point, local parameter pointer, stream configuration, buffer pointer, phase increment, and volume control.
- `struct dsp_spos_control_block` is the SP OS global control block, including HFG tree roots, stack/control pointers, trap/spurious interrupt flags, task header pointers, activity flags, and saved registers.
- The later SCB-specific structures, such as codec, SRC, mixer, asynchronous, SPDIF, SPIO, snoop, PCM reader, and vari-decimate blocks, specialize the same DSP parameter-memory contract for concrete firmware tasks.

## Control Flow

The header has no executable control flow. Its field order controls runtime behavior indirectly: `dsp_spos.c` casts initialized C structures to `u32 *` and writes them into BA1 parameter memory with `_dsp_create_scb()` and `_dsp_create_task_tree()`. DSP code then follows the `next_scb`, `sub_list_ptr`, `entry_point`, and `this_spb` fields to execute task trees and stream pipelines.

## Dependencies

The only direct include is `<asm/byteorder.h>`, used by `___DSP_DUAL_16BIT_ALLOC`. It depends on kernel integer aliases such as `u16` and `u32` being available through surrounding kernel include context. The structure names are consumed by `cs46xx_dsp_spos.h`, `cs46xx_dsp_task_types.h`, and `dsp_spos.c`.

## Integration Points

This file integrates host code with firmware by freezing offsets. For example, `dsp_spos.c` initializes `struct dsp_spos_control_block`, `struct dsp_generic_scb`, and several specialized SCBs, then downloads them to fixed addresses from `dsp_spos.h`. Helper code in `dsp_spos.h` also assumes offsets such as `SCBsubListPtr` and `SCBVolumeCtrl` match the structures here.

## Risks

- Any field reordering, packing change, or endian macro mistake changes the binary layout seen by the DSP and can break audio routing, DMA, or task scheduling.
- Several words are marked host-only or DSP-only in comments; violating those ownership rules risks torn host/DSP updates because the host only has atomic dword writes.
- The layout relies on natural kernel C structure layout matching 32-bit DSP words; adding compiler attributes or fields without offset validation would be dangerous.
- Many constants are magic DSP sentinel values, so mistakes may fail only at runtime on hardware.

## Test/Build Signals

This header is exercised by building the CS46xx ALSA PCI driver, especially with `CONFIG_SND_CS46XX_NEW_DSP`. Runtime validation requires firmware download and DSP startup paths that create SCBs. Useful signals include successful driver probe, lack of `dsp_spos` symbol/SCB setup errors, working PCM playback/capture, and proc dumps under the DSP proc directory when `CONFIG_SND_PROC_FS` is enabled.
