# Research: sources/linux/drivers/media/pci/bt8xx/bttv-audio-hook.c

## Purpose

`bttv-audio-hook.c` contains board-specific audio routing and volume hooks for bttv cards that control audio through GPIO pins rather than a standard I2C audio subdevice. These hooks are referenced from board definitions and update either GPIO output bits or V4L2 tuner audio status depending on whether the caller is setting a mode or querying current capabilities.

## Important APIs/Data Structures

All exported-at-linkage functions use bttv/V4L2 state:

- `winview_volume(struct bttv *btv, __u16 volume)`: bit-bangs a PT2254A volume control through WinView GPIO clock/data/strobe pins.
- Audio mode hooks with signature `void (*)(struct bttv *btv, struct v4l2_tuner *t, int set)`: `gvbctv3pci_audio()`, `gvbctv5pci_audio()`, `avermedia_tvphone_audio()`, `avermedia_tv_stereo_audio()`, `lt9415_audio()`, `terratv_audio()`, `winfast2000_audio()`, `pvbt878p9b_audio()`, `fv2000s_audio()`, `windvr_audio()`, and `adtvk503_audio()`.
- GPIO helpers from bttv infrastructure: `gpio_read()`, `gpio_write()`, `gpio_inout()`, `gpio_bits()`, `btaor()`, and optional `bttv_gpio_tracking()`.
- V4L2 tuner fields: `audmode` and `rxsubchans` using `V4L2_TUNER_MODE_*` and `V4L2_TUNER_SUB_*`.

## Control Flow

Most hooks branch on `set`. When `set == 0`, the hook reports supported or detected audio subchannels by filling `t->rxsubchans` and chooses a default `t->audmode`, then returns without changing routing. When `set != 0`, it maps the requested `t->audmode` to board-specific GPIO bit values and writes only the relevant mask.

Several hooks short-circuit for radio users (`btv->radio_user`) because TV audio routing GPIOs should not be changed while radio is active. Some hooks infer current audio state from GPIO input bits, as in `gvbctv5pci_audio()`, or force mono when a detection GPIO is set, as in `lt9415_audio()`.

`winview_volume()` is different from the mode hooks: it converts a 16-bit volume value to a 32-level logarithmic PT2254A code, shifts 18 bits over GPIO with small delays, then pulses strobe.

## Dependencies

The file includes `bttv-audio-hook.h` and `linux/delay.h`. Through the header it depends on `bttvp.h`, V4L2 tuner definitions, bttv GPIO macros/functions, `struct bttv`, and board-specific GPIO constants such as the WinView PT2254 pins. It is linked into `bttv.o` by the Makefile.

## Integration Points

`bttv-cards.c` assigns these functions to `struct tvcard` fields such as `audio_mode_gpio` and `volume_gpio`. During card initialization, `bttv_init_card2()` copies selected hooks into the live `struct bttv`, and the main bttv driver can call them when userspace changes tuner audio mode or volume. Optional GPIO tracking integrates with the driver's debug/logging support.

## Risks

- GPIO masks and values are board-specific magic numbers; an incorrect mask can mute audio, route the wrong source, or disturb unrelated GPIO functions such as remote control.
- Some comments note untested or variant-dependent behavior, especially cards with optional TDA9874A/TDA9874-style decoders.
- The query paths often report broad capability masks even when hardware detection is limited, so userspace may request modes that only approximate actual board support.
- Delay-sensitive bit-banging in `winview_volume()` and MSP/audio control paths may fail if timing assumptions are changed casually.

## Test/Build Signals

Build signals are successful linkage into `bttv.o` and matching prototypes with `bttv-audio-hook.h`. Runtime signals include correct audio mode switching through V4L2 tuner controls, no GPIO tracking anomalies when debug is enabled, preserved radio behavior on radio-capable cards, and audible/observable volume changes on WinView hardware. Because behavior is hardware-specific, regression confidence mainly comes from testing representative cards for each hook family.
