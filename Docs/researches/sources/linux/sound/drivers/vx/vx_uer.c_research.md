# Research: sources/linux/sound/drivers/vx/vx_uer.c

## Purpose

`vx_uer.c` implements IEC958/UER digital audio status, clock-source selection, internal sample-clock programming, external frequency detection, and clock-change notification for Digigram VX cards.

## Important APIs and Data Structures

- Shared functions include `vx_set_internal_clock()`, `vx_set_iec958_status()`, `vx_set_clock()`, and `vx_change_frequency()`.
- Internal helpers include `vx_modify_board_clock()`, `vx_modify_board_inputs()`, `vx_read_one_cbit()`, `vx_write_one_cbit()`, `vx_read_uer_status()`, `vx_calc_clock_from_freq()`, and `vx_change_clock_source()`.
- State fields updated in `struct vx_core` include `clock_source`, `clock_mode`, `freq`, `freq_detected`, `uer_detected`, `uer_bits`, `audio_source`, and `audio_source_target`.

## Control Flow

Clock changes begin in `vx_set_clock()`. The function first synchronizes the audio source when possible, then selects external UER sync when clock mode is external or auto-digital, otherwise selects internal quartz and programs the internal clock. When the effective frequency changes, it updates `chip->freq` and sends `CMD_MODIFY_CLOCK` with FIFO resynchronization.

Internal clock programming converts a requested frequency to the board-specific hex clock value with `vx_calc_clock_from_freq()`, then writes high/low frequency registers through byte or long accesses depending on PCMCIA versus non-PCMCIA hardware. IEC958 status writes iterate over 32 C bits and write each one to UER configuration registers.

Frequency-change interrupt handling calls `vx_change_frequency()`, which ignores internal-clock mode, reads UER status, decodes detected 32/44.1/48 kHz rates and consumer/professional mode, and stores valid detected frequencies.

## Dependencies

The file depends on Linux delay helpers, ALSA core definitions, VX register access macros, VX command helpers, and hardware callbacks for clock-source switching. It uses IEC958 status constants through VX core headers and sends DSP commands through `vx_send_msg()`.

## Integration Points

Mixer clock-mode and IEC958 controls call into this file. PCM prepare calls `vx_set_clock()` to match runtime sample rate. VX core reset initializes internal clock and IEC958 bits. The threaded IRQ handler calls `vx_change_frequency()` when the DSP reports frequency-change events.

## Risks

Clock switching mutes and unmutes DACs to avoid clicks, but failures or stale state can leave audio muted or clocked incorrectly. External mode depends on valid UER status and supports only the decoded 32/44.1/48 kHz values for detected frequency updates. Writing IEC958 bits one by one requires correct register addressing and locking. Clock-source changes while PCM is running are constrained by `vx_sync_audio_source()` and PCM rate checks elsewhere.

## Test and Build Signals

Build signals include successful references from mixer, PCM, and core code. Runtime signals include internal-clock register values changing with sample rate, clock-mode mixer changes selecting internal or UER sync, IEC958 status controls persisting in `uer_bits`, digital input frequency changes updating `freq_detected`, no DAC pops or stuck mute during source changes, and successful `CMD_MODIFY_CLOCK`/`CMD_RESYNC_AUDIO_INPUTS` transactions.
