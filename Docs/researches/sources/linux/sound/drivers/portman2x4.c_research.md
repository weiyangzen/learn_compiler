# Research: sources/linux/sound/drivers/portman2x4.c

## Purpose

`portman2x4.c` is the ALSA raw MIDI driver for the Midiman Portman 2x4 parallel-port MIDI interface. It detects a Portman device on parport, registers an ALSA card with four MIDI outputs and two MIDI inputs, and bit-bangs the device-specific parallel-port protocol.

## Important APIs and Data Structures

- Module parameters `index`, `id`, and `enable` select ALSA card instances.
- `struct portman` stores the `snd_card`, `snd_rawmidi`, parport device, register spinlock, input trigger modes, and input substream pointers.
- Hardware helpers include `portman_write_command()`, `portman_read_status()`, `portman_write_data()`, `portman_write_midi()`, `portman_read_midi()`, `portman_data_avail()`, and `portman_flush_input()`.
- RawMIDI callbacks are `snd_portman_midi_open()`, `snd_portman_midi_close()`, `snd_portman_midi_input_trigger()`, and `snd_portman_midi_output_trigger()`.
- Discovery and binding use `struct parport_driver portman_parport_driver` and `struct platform_driver snd_portman_driver`.

## Control Flow

Module initialization registers the platform driver first, then the parport driver. Parport discovery calls `snd_portman_attach()`, which allocates a platform device and temporarily stores the `struct parport *` as its driver data. Platform probe creates an ALSA card, registers and claims an exclusive parport device, allocates `struct portman`, probes the hardware handshake, creates the raw MIDI component, flushes inputs, sets platform driver data to the card, and registers the card.

Output trigger drains available bytes from the ALSA transmit queue under `reg_lock` and sends each byte through `portman_write_midi()`. That helper selects the output register, waits for `TXEMPTY`, strobes data, waits for echoed strobe transitions, and waits for `BUSY` to clear.

Input trigger only toggles per-port trigger bits. The parport IRQ callback `snd_portman_interrupt()` holds `reg_lock`, loops while `INT_REQ` is asserted, checks each input channel, reads MIDI bytes through `portman_read_midi()`, and passes them to `snd_rawmidi_receive()` only when the corresponding input trigger bit is active.

## Dependencies

The driver depends on Linux parport, platform device, spinlock, delay, and module APIs, plus ALSA card/rawmidi/control infrastructure. Hardware behavior depends on standard parallel-port data/status/control registers and Portman-specific multiplexing of status bits for data availability, data bits, strobe echo, transmit empty, interrupt request, and busy state.

## Integration Points

The file integrates parport hardware enumeration with ALSA by mapping each discovered Portman interface to one platform device and one ALSA raw MIDI device. `snd_rawmidi_set_ops()` connects ALSA raw MIDI streams to the parallel-port protocol. `card->private_free` releases and unregisters the parport device when the ALSA card is freed.

## Risks

Several hardware waits are busy loops using `cpu_relax()` with no timeout, so bad hardware, unplugged devices, or incorrect detection can hang in low-level I/O paths. `device_count` is global and assumes the number of discovered devices remains within `SNDRV_CARDS`. The parport detach callback is empty, so removal behavior relies on module teardown and card freeing rather than active hot-unplug cleanup. Input and output share one spinlock because command/data/status lines are multiplexed; missing that lock in future changes would corrupt bus transactions.

## Test and Build Signals

Build signals include successful compilation with parport and ALSA raw MIDI enabled. Runtime validation should show card registration with longname containing the parport base and IRQ, four output substreams and two input substreams named `Portman2x4 N`, working module unload cleanup, MIDI output on all four ports, MIDI input gated by trigger state, no parport claim failures, and no interrupt storms or hangs during probe and transfer.
