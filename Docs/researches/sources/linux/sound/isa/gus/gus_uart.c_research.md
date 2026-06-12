# Research: sources/linux/sound/isa/gus/gus_uart.c

## Purpose

`gus_uart.c` implements the GF1 MIDI UART as an ALSA rawmidi device. It handles MIDI input/output opens, closes, triggers, interrupt-driven transmit/receive, and suspend/resume of the UART command state.

## Important APIs/Data Structures

- `snd_gf1_rawmidi_new()` creates the rawmidi device and installs input/output ops.
- RawMIDI ops include output/input open, close, and trigger callbacks.
- IRQ callbacks `snd_gf1_interrupt_midi_in()` and `snd_gf1_interrupt_midi_out()` are installed into GF1 interrupt handler slots.
- `snd_gf1_uart_suspend()` and `snd_gf1_uart_resume()` reset and restore UART state.
- State lives in `gus->gf1.uart_cmd`, MIDI substream pointers, error counters, and `uart_cmd_lock`.

## Control Flow

Open callbacks reset the UART if needed, install the relevant interrupt handler, and store the rawmidi substream. Input open also drains pending receive bytes. Input trigger toggles the receive interrupt enable bit. Output trigger primes the TX FIFO with one byte if possible and enables transmit interrupts; output interrupts then continue pulling bytes from ALSA rawmidi until no bytes remain, at which point TX interrupts are disabled.

Input interrupts poll the UART status, handle framing and overrun bits, fetch bytes, and pass valid data to `snd_rawmidi_receive()`. Close callbacks reset the UART if the opposite direction is inactive, restore default handlers, and clear substream pointers. Resume restores handlers and command bits only if streams are still open.

## Dependencies

- Uses GF1 UART register macros/functions from `<sound/gus.h>`.
- Depends on ALSA rawmidi APIs and GF1 IRQ dispatch.
- Locking uses `uart_cmd_lock`, initialized by `snd_gus_create()`.

## Integration Points

- Board drivers call `snd_gf1_rawmidi_new()` when the MIDI UART should be exposed.
- GF1 IRQ dispatch in `gus_irq.c` calls the installed MIDI handlers.
- InterWave can disable hardware UART behavior through `gus->uart_enable` while still creating rawmidi plumbing.

## Risks

- The output trigger contains a busy wait for RX FIFO drain; excessive waits can affect latency.
- Input interrupt handling reads a status/data path with hardware quirks and must preserve locking around command state.
- Resume must handle streams closing concurrently with restoration; it rechecks active substreams under lock.
- Error counters are incremented but not otherwise surfaced here, so diagnostics depend on external visibility.

## Test/Build Signals

- RawMIDI enumeration should show "GF1" or "AMD InterWave" with duplex input/output flags.
- MIDI loopback or device tests should exercise input, output, simultaneous duplex, close/open cycles, and suspend/resume.
- Framing/overrun paths can be checked with debug instrumentation or fault-injection hardware.
