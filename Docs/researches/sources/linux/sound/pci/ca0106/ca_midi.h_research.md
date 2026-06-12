# Research: sources/linux/sound/pci/ca0106/ca_midi.h

## Purpose

`ca_midi.h` defines the private interface used by the CA0106 MIDI helper. It gives the generic raw-MIDI logic in `ca_midi.c` a hardware-neutral contract for register access, interrupt control, device identity lookup, stream state, and synchronization.

## Important APIs and Data Structures

- `CA_MIDI_MODE_INPUT` and `CA_MIDI_MODE_OUTPUT` alias the MPU-401 mode bits from `<sound/mpu401.h>`, allowing the helper to use familiar ALSA MIDI mode semantics.
- `struct snd_ca_midi` is the central state object. It stores:
  - ALSA handles: `rmidi`, `substream_input`, and `substream_output`.
  - Hardware identity: opaque `dev_id`, `channel`, and `port`.
  - Synchronization: `input_lock`, `output_lock`, and `open_lock`.
  - Runtime state: `midi_mode`, interrupt enable bits, interrupt pending masks, readiness masks, and UART command/ack bytes.
  - Parent-driver hooks: `interrupt_enable`, `interrupt_disable`, `read`, `write`, `get_dev_id_card`, and `get_dev_id_port`.
- `ca_midi_init(...)` is declared as the initializer that binds this structure to an ALSA rawmidi device.

## Control Flow

This header has no executable control flow, but it defines the flow contract. The parent CA0106 driver prepares a `struct snd_ca_midi` with callback pointers and hardware constants, then passes it to `ca_midi_init`. After initialization, the helper owns rawmidi open/close/trigger state and publishes an `interrupt` callback that the parent can call with device interrupt status.

## Dependencies

The header depends on Linux spinlocks, ALSA rawmidi types, ALSA card type declarations, and MPU-401 mode definitions. It intentionally keeps the hardware identity opaque through `void *dev_id`, with two accessor callbacks for the ALSA card and port number.

## Integration Points

`ca_midi.c` consumes every field in this structure. The parent CA0106 device code must supply the register access and interrupt control callbacks and must use the `interrupt` function pointer after initialization. ALSA integration is indirect through the rawmidi pointers and substream pointers stored here.

## Risks

- The structure is callback-heavy, so missing or mismatched callbacks become runtime failures rather than compile-time errors.
- The readiness masks are used with inverted logic in `ca_midi.c`; supplying masks with the wrong polarity would invert RX/TX behavior.
- `dev_id` is opaque, so lifetime correctness is owned by the parent driver.
- `port` and `channel` are present but not enforced by this header; callers must keep them consistent with the hardware callbacks.

## Test and Build Signals

There are no tests in the header. Compile-time signals are successful inclusion by `ca_midi.c` and any parent driver that constructs `struct snd_ca_midi`. Runtime confidence comes from `ca_midi_init` succeeding and subsequent rawmidi interrupts using the callback fields without null-pointer or mask errors.
