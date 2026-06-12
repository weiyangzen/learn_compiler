# Research: sources/linux/sound/usb/mixer_s1810c.c

## Purpose

`mixer_s1810c.c` implements the Presonus Studio 1810c, 1824, and 1824c USB mixer quirk. It programs vendor mixer/output routing so ALSA exposes split channels instead of relying on the hardware mixer, and it adds ALSA controls for front-panel style switches such as line mode, main mute, phantom power, headphone route, and 1824 mono.

## Important APIs/Data Structures

- `struct s1810c_ctl_packet` is the basic vendor command packet with selector, request fields, command tag, length, and value.
- `struct s1810c_state_packet` holds the longer 63-field state exchange used to read switch status.
- `struct s1810_mixer_state` stores the state sequence number plus `usb_mutex` and `data_mutex` for serialized control access.
- `snd_s1810c_send_ctl_packet()` sends vendor request `SC1810C_CMD_REQ`.
- `snd_sc1810c_get_status_field()` performs the required set-state/get-state pair and extracts one state field.
- `snd_s1810c_init_mixer_maps()` initializes device-specific output and matrix routing.
- `snd_sc1810_init_mixer()` is the entry point called from `mixer_quirks.c`.

## Control Flow

Initialization first bails out if another mixer has already been added for the chip, then programs routing maps according to USB ID. The 1810c path sends a long sequence of mixer and output commands to set initial levels, connect analog and S/PDIF outputs, and route DAW pairs to main, line, and S/PDIF outputs. The 1824/1824c path sets all output faders to unity and maps DAW pairs across line, S/PDIF, and ADAT output pairs while muting all unrelated crossings.

After routing, `snd_sc1810_init_mixer()` allocates private state, initializes mutexes, installs a private-free hook, seeds `seqnum` to 1, and creates common switch controls. It then adds 1810c-only headphone A/B routing or 1824-family mono output control. Switch `get` locks data, performs a synchronized USB state read, and returns either enum or boolean data. Switch `put` reads current hardware state, compares it with the requested value, updates the packed value in `kctl->private_value`, and sends a device selector command for the appropriate control ID.

## Dependencies

The file depends on USB control messaging through `snd_usb_ctl_msg()`, ALSA mixer/control structures, `usb_mixer_interface.private_data`, mutex guards, little-endian packet fields, and USB IDs dispatched by `mixer_quirks.c`. It uses generic mixer allocation/free helpers from `mixer.h` and `helper.h`.

## Integration Points

`mixer_quirks.c` calls `snd_sc1810_init_mixer()` for USB IDs `0x194f:010c`, `0x194f:0107`, and `0x194f:010d`. The controls are registered as ALSA mixer controls and use `usb_mixer_elem_info` storage so they integrate with the generic USB mixer lifetime model. `mixer->private_free` releases the Presonus state when the mixer is destroyed.

## Risks

The protocol is explicitly reverse-engineered and contains guessed fields, duplicated command sequences, and model-specific hardcoded channel layouts. Several initialization sends ignore individual command return values because `snd_s1810c_init_mixer_maps()` does not stop on failed `snd_s1810c_send_ctl_packet()` calls. The packed `private_value` layout ties together state field index, control ID, and cached value; changing bit assignments or adding multi-bit controls would need care. Phantom power and routing controls affect external hardware, so wrong defaults or stale cached values can have audible or electrical consequences.

## Test/Build Signals

Build signals are successful compilation with `CONFIG_SND_USB_AUDIO` and no missing Presonus declaration from `mixer_s1810c.h`. Runtime validation should confirm probe succeeds for all three USB IDs, ALSA exposes the expected switch names, `amixer cget/cset` reflects hardware state, routing produces DAW pair output on the documented channels, and repeated suspend/resume or mixer re-probe does not double-initialize controls.
