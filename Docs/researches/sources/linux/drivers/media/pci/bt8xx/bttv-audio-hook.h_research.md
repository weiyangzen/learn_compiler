# Research: sources/linux/drivers/media/pci/bt8xx/bttv-audio-hook.h

## Purpose

`bttv-audio-hook.h` declares the board-specific GPIO audio and volume hook functions implemented in `bttv-audio-hook.c`. It lets the bttv card database assign function pointers for cards whose audio routing is not fully handled by standard I2C audio subdevices.

## Important APIs/Data Structures

- Includes `bttvp.h`, which provides `struct bttv`, V4L2 tuner types, and bttv-private GPIO helpers/macros used by the implementations.
- Volume hook:
  - `winview_volume(struct bttv *btv, __u16 volume)`
- Audio mode hooks:
  - `lt9415_audio()`
  - `avermedia_tvphone_audio()`
  - `avermedia_tv_stereo_audio()`
  - `terratv_audio()`
  - `gvbctv3pci_audio()`
  - `gvbctv5pci_audio()`
  - `winfast2000_audio()`
  - `pvbt878p9b_audio()`
  - `fv2000s_audio()`
  - `windvr_audio()`
  - `adtvk503_audio()`

Each audio mode hook has the same signature: `struct bttv *` for device state, `struct v4l2_tuner *` for requested/reported audio mode, and `int set` to distinguish query from update behavior.

## Control Flow

The header has no runtime control flow. It provides prototypes so `bttv-cards.c` can reference hook functions in `bttv_tvcards[]` initializers and so other bttv code can call through typed function pointers copied into `struct bttv`.

## Dependencies

The header depends on bttv-private definitions rather than only public V4L2 headers. That is appropriate because these hooks manipulate bttv GPIO state and are compiled inside the bttv driver. The implementation also depends on delay helpers, but callers only need the declarations here.

## Integration Points

The Makefile links `bttv-audio-hook.o` and `bttv-cards.o` into the same `bttv.o` composite object, so the card table can assign these symbols directly. `bttv-cards.c` uses the prototypes for entries such as AVerMedia, TerraTV, WinFast, GV-BCTV, PixelView, FlyVideo, Canopus WinDVR, and AD-TVK503 boards.

## Risks

- Prototype drift between this header and `bttv-audio-hook.c` would break card table assignments or function-pointer calls at build time.
- Because the hooks operate on private bttv structures, changes in `bttvp.h` can affect all hook implementations.
- Adding a new hook requires updating both implementation and header if it will be referenced outside the implementation file.

## Test/Build Signals

The main signal is successful `bttv.o` compilation with card initializers that reference these functions. Runtime testing should verify that cards using these hooks can query and set V4L2 tuner audio modes and that volume hooks are assigned only to compatible hardware.
