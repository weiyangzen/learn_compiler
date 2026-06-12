# Research: sources/linux/sound/pci/cs46xx/dsp_spos.h

## Purpose

This header provides new-DSP-only constants and inline helpers for the CS46xx SPOS implementation. It defines DSP memory sizes and offsets, known firmware instruction opcodes requiring relocation, fixed sample-buffer/task/SCB addresses, SCB field offsets, runtime configuration flags, stream register bit masks, SP-only register addresses, bit-wrapping for SPDIF channel status, and inline SCB update/volume writes.

## Important APIs/Data Structures

- `DSP_MAX_SYMBOLS` and `DSP_MAX_MODULES` bound SPOS symbol/module tracking.
- `DSP_CODE_BYTE_SIZE`, `DSP_PARAMETER_BYTE_SIZE`, `DSP_SAMPLE_BYTE_SIZE`, and corresponding byte offsets define BA1 memory layout for code, parameter, and sample segments.
- `enum wide_opcode` lists wide DSP branch/call instruction forms that `dsp_spos.c` may relocate.
- Sample, stack, SCB, hyper-foreground, and offset constants such as `MIX_SAMPLE_BUF1`, `FG_STACK`, `SPOSCB_ADDR`, `TIMINGMASTER_SCB_ADDR`, `HFG_TREE_SCB`, `SCBsubListPtr`, and `SCBVolumeCtrl` are used to lay out the DSP graph.
- `RSCONFIG_*` masks define stream modulo, sample size, DMA direction, stream number, max DMA size, enable, and priority bits.
- SP-only register constants such as `SP_SPDOUT_CONTROL`, `SP_SPDIN_CONTROL`, and `SP_SPDOUT_CSUV` are accessed through the SPIO write task rather than direct host MMIO.
- `_wrap_all_bits()` reverses bit order within a byte for IEC958/SPDIF channel status handling.
- `cs46xx_dsp_spos_update_scb()` writes an SCB's next/sublist links to DSP memory and marks the descriptor updated.
- `cs46xx_dsp_scb_set_volume()` writes target/current volume words and records cached volume state.

## Control Flow

The header is active only under `CONFIG_SND_CS46XX_NEW_DSP`. Its inline helpers perform direct register writes: `cs46xx_dsp_spos_update_scb()` updates the SCB link word at `SCBsubListPtr`, while `cs46xx_dsp_scb_set_volume()` writes two consecutive volume-control words. These helpers are called when graph links change, mixer volume changes, and resume needs to replay cached state.

## Dependencies

The header assumes inclusion after local driver types and MMIO helpers are visible, especially `struct snd_cs46xx`, `struct dsp_scb_descriptor`, and `snd_cs46xx_poke()`. It is included by `cs46xx_lib.c` and `dsp_spos.c`, and its constants must match structures from `cs46xx_dsp_scb_types.h` and firmware expectations.

## Integration Points

`dsp_spos.c` uses the fixed addresses to create base SCBs and task trees, route mixers, create async SPDIF tasks, and write SP-only registers via `cs46xx_poke_via_dsp()`. `cs46xx_lib.c` uses constants such as `SCBVolumeCtrl` and channel/status definitions while preparing PCM streams and mixer controls. The `wide_opcode` enum is used by code relocation during module load.

## Risks

- Fixed memory addresses must not overlap incorrectly; changing one address can collide with buffers, task headers, or SCBs.
- Offset constants must match the exact SCB structure layout; bad `SCBsubListPtr` or `SCBVolumeCtrl` values corrupt links or volume state.
- `_wrap_all_bits()` is easy to misuse because IEC958 status bytes are stored in a DSP-specific bit order.
- Inline helpers assume `sub_list_ptr`, `next_scb_ptr`, and `scb` are valid; callers must avoid deleted or partially initialized descriptors.
- The `UseASER1Input` compile-time choice hardcodes async input selection.

## Test/Build Signals

This file is covered by new-DSP builds. Runtime signals include successful SCB graph initialization at the fixed addresses, working volume changes that persist over resume, correct SPDIF channel-status updates, successful PCM period interrupts from configured stream numbers, and proc dumps showing expected SCB/link addresses.
