# Research: sources/linux/sound/pci/ice1712/delta.h

## Purpose
`delta.h` is the board-definition header for the Delta-family ICE1712 support code. It names supported devices, assigns their subvendor identifiers, declares the Delta card-info table, and documents the GPIO bit layout used by `delta.c`.

## Important APIs/Data Structures
- `DELTA_DEVICE_DESC` is a module/device description fragment listing the supported Delta, VX442, Mediastation, and Edirol cards.
- `ICE1712_SUBDEVICE_*` constants define the subvendor IDs used by the core probe path and `delta.c` dispatch logic.
- `extern struct snd_ice1712_card_info snd_ice1712_delta_cards[];` is the only exported symbol declaration from this header.
- GPIO macros define shared Delta pins (`ICE1712_DELTA_DFS`, S/PDIF status pins), model-specific word-clock/input-select pins, AKM serial lines, CS8427 SPI pins, and VX442 select pins.

## Control Flow
This header has no executable control flow. Its constants drive control flow in `delta.c`: subvendor IDs select initialization branches, while GPIO masks are passed to low-level GPIO writes, AKM private templates, and ALSA mixer-control definitions.

## Dependencies
- Requires `struct snd_ice1712_card_info` from `ice1712.h` at inclusion sites.
- The bit definitions assume the ICE1712 indirect GPIO registers accessed by `snd_ice1712_read` and `snd_ice1712_write`.
- The subvendor constants must match EEPROM or PCI subsystem IDs read by `ice1712.c`.

## Integration Points
- Included by `delta.c` for board IDs and pin masks.
- Included by `ice1712.c` so the core driver can reference `snd_ice1712_delta_cards[]` in its card table list.
- GPIO constants are also used indirectly by generic helpers such as `ICE1712_GPIO` and `snd_ice1712_akm4xxx_init` through board-specific templates.

## Risks
- Many GPIO bits are reused differently across card revisions; accidental reuse outside the correct subvendor branch can drive the wrong external chip.
- Some comments document polarity, such as low-active chip selects and status pins; code using these macros must preserve that inversion.
- Dummy or revised subvendor IDs such as Delta1010E and Delta66E are part of runtime normalization, so changing IDs can break revised-card detection.

## Test/Build Signals
- Compile-time signal is successful inclusion by both `delta.c` and `ice1712.c` without duplicate definitions.
- Probe-time signal is correct model matching from the constants to the entries in `snd_ice1712_delta_cards[]`.
- Runtime signal is that GPIO-backed controls manipulate the documented pins and expose the expected polarity for word-clock and S/PDIF status controls.
