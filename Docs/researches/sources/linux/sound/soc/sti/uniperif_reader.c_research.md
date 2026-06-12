# Research: sources/linux/sound/soc/sti/uniperif_reader.c

## Purpose
`uniperif_reader.c` implements capture behavior for STI uniperipheral reader blocks. It supports PCM and TDM capture, programs FIFO/format/TDM registers, handles capture IRQ errors, and installs capture-specific DAI operations.

## Important APIs/Data Structures
- `uni_reader_pcm_hw` defines non-TDM capture constraints.
- `uni_reader_dai_ops` provides startup, shutdown, prepare, probe, trigger, hw_params, set_fmt, and set_tdm_slot.
- `uni_reader_init()` initializes the reader state, selects PCM or TDM hardware constraints, requests the shared IRQ, and initializes the IRQ lock.

## Control Flow
Startup stores the active substream and installs TDM channel/format constraints when in TDM mode. Prepare requires the reader to be stopped, computes DMA trigger limits from frame size, configures PCM or TDM register layout, applies DAI format and polarity, clears pending interrupts, enables error masks, and resets the hardware. Trigger start clears/enables FIFO error interrupt, sets operation to PCM data, and moves state to started. Trigger stop turns operation off, masks interrupts, and returns to stopped. IRQ handling clears status and stops the PCM stream on FIFO overflow/error.

## Dependencies
The file depends on `uniperif.h` register macros and common helpers such as `sti_uniperiph_reset()`, `sti_uniperiph_fix_tdm_chan()`, `sti_uniperiph_fix_tdm_format()`, `sti_uniperiph_dai_hw_params()`, `sti_uniperiph_dai_set_fmt()`, and `sti_uniperiph_set_tdm_slot()`.

## Integration Points
The common STI driver calls `uni_reader_init()` for capture compatibles and receives DAI ops through `uni->dai_ops`. DMA setup is finalized by the common DAI probe using the FIFO physical address calculated in `sti_uniperif.c`.

## Risks
Capture supports only trigger start/stop, not pause/resume. TDM word-position programming documents a hardware bug where some LSB/MSB ordering cannot be represented and must be handled by userspace. Trigger-limit validation mirrors the player path and needs frame-size coverage. The reader IRQ only treats FIFO error explicitly even though prepare also enables DMA and memory-block-read masks.

## Test/Build Signals
Runtime tests should cover PCM capture, TDM capture, TDM slot masks and constraints, FIFO overflow IRQ-to-XRUN behavior, repeated startup/shutdown cycles, and correct reset/interrupt mask state after stop.
