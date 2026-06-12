# Research: sources/linux/sound/pci/pcxhr/pcxhr_core.c

## Purpose

This file implements low-level PCXHR hardware access: PLX and DSP register IO, Xilinx/DSP firmware transfer primitives, RMH command serialization, DSP pipe state changes, cached IO register writes, interrupt top-half handling, threaded IRQ work, async error decoding, and timer-based PCM pointer advancement.

## Important APIs/Data Structures

- Register macros map PLX mailbox/IRQ/chip-control offsets and DSP HI08 offsets to byte/long IO helpers using `mgr->port[]`.
- `pcxhr_send_it_dsp()` sends DSP interrupt commands with optional HF bit management and wait delays.
- Firmware primitives include exported `pcxhr_reset_xilinx_com()`, `pcxhr_reset_dsp()`, `pcxhr_enable_dsp()`, `pcxhr_load_xilinx_binary()`, `pcxhr_load_eeprom_binary()`, `pcxhr_load_boot_binary()`, and `pcxhr_load_dsp_binary()`.
- `struct pcxhr_cmd_info` and `pcxhr_dsp_cmds[]` define RMH opcodes, expected status lengths, and variable status encodings for every command enum declared in `pcxhr_core.h`.
- Exported RMH APIs are `pcxhr_init_rmh()`, `pcxhr_set_pipe_cmd_params()`, `pcxhr_send_msg()`, `pcxhr_set_pipe_state()`, `pcxhr_write_io_num_reg_cont()`, `pcxhr_interrupt()`, and `pcxhr_threaded_irq()`.

## Control Flow

Firmware loading bit-bangs Xilinx images through PLX chip-control bits and transfers DSP images as 24-bit words through HI08 TX registers after polling transfer-ready bits. Boot and main-DSP stages coordinate with mailbox/HF handshakes before waiting for DSP check bits.

RMH messaging serializes through `mgr->msg_lock`: `pcxhr_send_msg_nolock()` requests the DSP message semaphore, waits for check bits, sends the command header, optional command length, all command words, waits for completion, reads fixed or variable status words, and resets the semaphore. `pcxhr_write_io_num_reg_cont()` shares the same lock but bypasses redundant writes by comparing the cached `io_num_reg_cont`.

Pipe start/stop first reads current state from mailbox 2. Start calls `CMD_CAN_START_PIPE` until all requested pipes are prepared, toggles pipe configuration, sends DSP IRQA, polls for state convergence, and, for stop, issues `CMD_STOP_PIPE` afterward. Interrupt handling clears the PLX doorbell in the top half, records source bits, and wakes the thread for timer or async work. The threaded handler updates stream timer positions from DSP mailbox time and then processes async/event notifications.

## Dependencies

The file depends on `pcxhr.h` for manager/chip/stream fields, `pcxhr_core.h` for command IDs and exported constants, `pcxhr_hwdep.h` for firmware index context, and `pcxhr_mixer.h` for shared driver relationships. It uses Linux IO port access, firmware, IRQ, delay, PCI, and ALSA core APIs.

## Integration Points

`pcxhr.c` calls clock/pipe/message helpers and registers the IRQ handlers from this file. `pcxhr_hwdep.c` calls firmware-loading helpers, DSP enable/reset, and pipe allocation state operations. `pcxhr_mixer.c` and `pcxhr_mix22.c` send RMH commands through `pcxhr_send_msg()` and use IO register constants from the matching header.

## Risks

This code is tightly coupled to DSP timing and register handshakes; polling timeout values and atomic/non-atomic delay choices affect probe and runtime reliability. RMH command length and status handling must not overflow fixed arrays, especially for `PCXHR_SIZE_MAX_LONG_STATUS` async responses. The timer pointer path drops and reacquires `mgr->lock` around `snd_pcm_period_elapsed()`, so state must remain valid across callbacks. Async source parsing depends on DSP response layout and can mis-account errors if lengths are malformed.

## Test/Build Signals

Build signals include successful linkage of exported core APIs. Runtime signals include successful firmware stage handshakes, no RMH timeout/error logs during mixer/PCM operations, stable pipe start/stop, PCM period elapsed callbacks at expected granularity, correct wrap handling for 24-bit DSP time, and meaningful async xrun counters in proc diagnostics.
