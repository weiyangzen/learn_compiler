# Research: sources/linux/sound/pci/emu10k1/emumpu401.c

## Purpose

`emumpu401.c` implements the MPU-401 UART raw MIDI layer for the main EMU10K1/Audigy ALSA driver. It creates one MIDI port on EMU10K1 cards and two MIDI ports on Audigy cards, handles open/close/trigger operations, sends reset/UART commands with ACK polling, moves bytes between hardware and ALSA rawmidi substreams, and wires MIDI interrupt callbacks into the shared card interrupt path.

## Important APIs/Data Structures

- Mode bits `EMU10K1_MIDI_MODE_INPUT` and `EMU10K1_MIDI_MODE_OUTPUT` track whether either side of a rawmidi device is open.
- `mpu401_read()` and `mpu401_write()` abstract the hardware access difference: Audigy uses indexed pointer registers via `snd_emu10k1_ptr_read/write()`, while non-Audigy EMU10K1 uses direct I/O port offsets.
- MPU helpers expose data/status and data/command operations plus status predicates for RX availability and TX readiness.
- `struct snd_emu10k1_midi` comes from `sound/emu10k1.h` and stores the owning `snd_emu10k1`, rawmidi object, input/output substreams, mode bits, locks, interrupt masks, register port base, pending-bit masks, and callback pointer.
- ALSA rawmidi callbacks are collected in `snd_emu10k1_midi_output` and `snd_emu10k1_midi_input`.
- Public setup functions are `snd_emu10k1_midi()` for a single EMU10K1 UART and `snd_emu10k1_audigy_midi()` for Audigy's two UARTs.

## Control Flow

`snd_emu10k1_midi()` calls `emu10k1_midi_init()` for device 0 named `EMU10K1 MPU-401 (UART)`, then fills the interrupt enable masks, port base `MUDATA`, pending-bit masks, and callback for the single UART. `snd_emu10k1_audigy_midi()` initializes device 0 as `Audigy MPU-401 (UART)` using `A_MUDATA1` and device 1 as `Audigy MPU-401 #2` using `A_MUDATA2`, each with its own interrupt masks and callback.

`emu10k1_midi_init()` creates an ALSA rawmidi device with one input and one output substream, initializes open/input/output locks, assigns rawmidi stream ops, marks the device as duplex input/output, stores `struct snd_emu10k1_midi` as private data, and installs `snd_emu10k1_midi_free()` to clear the runtime links at teardown.

Input and output open callbacks set the relevant mode bit and substream pointer under `open_lock`. If the opposite direction is already open, they skip hardware reinitialization. Otherwise they issue `MPU401_RESET` followed by `MPU401_ENTER_UART`, both requiring ACK. Close callbacks disable the relevant RX or TX interrupt, clear the mode bit and substream pointer, and reset the UART only when both directions are now closed.

Input trigger simply enables or disables RX interrupts. Output trigger first writes up to four bytes synchronously while the UART reports TX-ready, then enables TX-empty interrupts for the remaining stream; trigger down disables TX interrupts.

The shared interrupt path calls either `snd_emu10k1_midi_interrupt()` or `snd_emu10k1_midi_interrupt2()`, both of which call `do_emu10k1_midi_interrupt()`. That function disables MIDI interrupts if the rawmidi object has been freed, receives one byte when RX is pending and input is enabled, clears RX data when input is not enabled, transmits one byte when TX is pending and output data is available, and disables TX interrupts once the ALSA transmit queue is empty.

## Dependencies

The file depends on ALSA rawmidi APIs, the private EMU10K1 driver state in `sound/emu10k1.h`, low-level register access helpers, interrupt enable/disable helpers, Linux spinlocks, and core device logging. It relies on the main EMU10K1 interrupt handler to read the global interrupt-pending register and invoke the per-UART `midi->interrupt` callback with the pending status bits.

## Integration Points

`emu10k1.c` calls `snd_emu10k1_midi()` for non-Audigy cards and `snd_emu10k1_audigy_midi()` for Audigy cards. The registered callbacks integrate with `emu->midi` and `emu->midi2`, whose `interrupt` function pointer is later consumed by the card IRQ handler. ALSA exposes the created devices through the rawmidi subsystem, and user MIDI clients interact through standard rawmidi open, close, trigger, transmit, and receive paths.

## Risks

The implementation is interrupt-driven and lock-sensitive. Input, output, and open state use separate spinlocks; changing their ordering can race close, trigger, and IRQ paths. The code reads or writes only one byte per interrupt event, so interrupt enable/disable logic must avoid both lost wakeups and TX-empty interrupt storms. ACK polling is a bounded busy wait; hardware that fails to acknowledge reset or UART mode causes open to fail with `-EIO`. Audigy and non-Audigy register access paths differ, so the port base and interrupt masks must match the selected chip class. If rawmidi teardown clears `rmidi` while interrupts remain enabled, the interrupt path defensively disables both MIDI interrupt sources.

## Test/Build Signals

Build signals include successful compilation of `snd-emu10k1.o` with rawmidi support and declarations matching `sound/emu10k1.h`. Runtime signals include one rawmidi device on EMU10K1 cards, two on Audigy cards, successful reset and UART ACK during first open, duplex input/output open without redundant reset, input bytes delivered through `snd_rawmidi_receive()`, output bytes drained through immediate writes and TX interrupts, interrupt sources disabled on close or empty output queue, and no MIDI-related IRQ storm after rawmidi device teardown.
