# Research: sources/linux/drivers/media/pci/bt8xx/bttv-cards.c

## Purpose

`bttv-cards.c` is the bttv driver's board database and board-specific initialization layer. It maps PCI subsystem IDs to bttv board types, defines the large `bttv_tvcards[]` table, applies module-parameter overrides, performs EEPROM/GPIO-based card and tuner detection, initializes special hardware, loads optional firmware, configures tuner/audio subdevices, provides custom mux-selection helpers, and applies chipset workarounds.

## Important APIs/Data Structures

- Module parameters: `card[]`, `pll[]`, `tuner[]`, `svhs[]`, `remote[]`, `audiodev[]`, `audiomux[]`, `triton1`, `vsfx`, `latency`, `gpiomask`, `audioall`, and obsolete `autoload`.
- `struct CARD cards[]`: maps PCI subsystem IDs to board numbers and names.
- `struct tvcard bttv_tvcards[]`: the central board-definition table. Entries describe name, input count, S-Video input, mux selection, GPIO masks/mux/mute values, tuner type/address, PLL, radio/remote flags, DVB capability, GPIO audio/volume hooks, and custom `muxsel_hook`s.
- Public bttv setup functions:
  - `bttv_idcard(struct bttv *btv)`
  - `bttv_init_card1(struct bttv *btv)`
  - `bttv_init_card2(struct bttv *btv)`
  - `bttv_init_tuner(struct bttv *btv)`
  - `bttv_tda9880_setnorm(struct bttv *btv, u32 gpiobits)`
  - `bttv_check_chipset(void)`
  - `bttv_handle_chipset(struct bttv *btv)`
- Board helper families: EEPROM parsers for Hauppauge, AVerMedia, Osprey, Modtec; GPIO detectors for FlyVideo and Miro/Pinnacle; TEA575x radio operations; firmware upload for Hauppauge PVR; and custom mux/init functions for PXC200, RTV24, PCI-8604PW, IDS Eagle, LMLBT4x, RemoteVision, Tibet CS16, Kodicom, X-Guard, Picolo Tetra, IVC120, Phytec, GeoVision, TD3116, and related boards.

## Control Flow

Card identification begins in `bttv_idcard()`. It builds `btv->cardid` from PCI subsystem fields, searches `cards[]`, sets `btv->c.type` on a match, then allows a per-device `card[]` module option to override detection. It can also override GPIO audio mux settings globally through `audioall`, `audiomux[]`, and `gpiomask`.

Initialization is split around I2C registration. `bttv_init_card1()` handles early actions such as resetting MSP34xx audio chips, booting Hauppauge PVR firmware, enabling hardware I2C for selected DVB boards, unlocking Adlink/PCI-8604PW boards, and resetting Bt878A audio when the card is not DVB. `bttv_init_card2()` runs after I2C is available: it may identify unknown boards by EEPROM, perform GPIO/EEPROM tuner detection, initialize board-specific mux hardware, configure PLL defaults and overrides, choose tuner type, set S-Video/digital/radio/remote/GPIO IRQ/audio hooks, probe optional RDS and audio subdevices, and warn if no audio device is found.

`bttv_init_tuner()` instantiates tuner I2C subdevices for radio, demod, and TV-with-demod address groups, sends a `tuner_setup` with type/address/mode mask to all tuner subdevices, and applies TDA9887 private configuration when needed.

The custom mux helpers are called later by input-selection code through table-provided hooks. They translate logical input numbers into GPIO writes or I2C writes for boards whose external analog switches do not match the normal Bt8xx mux bits.

Chipset handling is separate. `bttv_check_chipset()` inspects global PCI quirk flags and records ETBF/VSFX/latency needs. `bttv_handle_chipset()` applies those quirks per device through either bttv interrupt-mask behavior for Bt848 or Bt878 PCI config bits.

## Dependencies

This file depends on Linux delay, module, PCI, firmware, checksum, unaligned access, and MMIO support. It includes `bttvp.h`, V4L2 common helpers, `media/i2c/tvaudio.h`, and `bttv-audio-hook.h`. It calls bttv-private GPIO, I2C, EEPROM, logging, tuner, and subdevice helpers, plus media helpers such as `v4l2_i2c_new_subdev()`, `tveeprom_hauppauge_analog()`, `snd_tea575x_hw_init()`, `request_firmware()`, and `pci_*` config accessors.

## Integration Points

The file is linked into the `bttv` composite module. Its board table drives behavior in the main bttv driver for video inputs, audio routing, tuner setup, radio support, remote support, DVB capability, and mux selection. It integrates with `bttv-audio-hook.c` by assigning GPIO audio functions into board entries. It coordinates with Kconfig/Makefile-selected I2C media subdrivers (`msp3400`, `tvaudio`, `tda7432`, `saa6588`, `tuner`) and with firmware loading for `hcwamc.rbf`.

## Risks

- The board table is large and heavily data-driven; a small wrong field can break a specific board without affecting builds.
- Module overrides mutate board-table GPIO values for the selected card type, so behavior can be global to that table entry rather than isolated to a single instance.
- Many helpers rely on board-specific GPIO magic numbers and delay sequences discovered empirically.
- EEPROM parsing must avoid overriding explicit user card selections; Osprey handling contains explicit guard logic for this.
- Multi-controller boards use the `master[]` array and shared switch status; detection order and card numbering are part of the hardware contract.
- Firmware upload for Hauppauge PVR depends on `hcwamc.rbf` being available to the kernel firmware loader.

## Test/Build Signals

Build signals include successful `bttv.o` linkage with all referenced audio hooks, tuner helpers, firmware declarations, and board symbols. Runtime signals include correct card detection logs, successful EEPROM reads where expected, accurate tuner/radio/remote detection, successful audio subdevice probing or intentional absence, working input switching for custom mux boards, valid firmware upload messages for PVR cards, and chipset quirk logs only on affected host bridges. Hardware coverage across representative board families is essential because most behavior is table- and GPIO-specific.
