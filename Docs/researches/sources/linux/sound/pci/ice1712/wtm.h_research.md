# Research: sources/linux/sound/pci/ice1712/wtm.h

## Purpose

`wtm.h` declares Waveterminal 192M device identification and codec I2C addresses for the WTM board driver.

## Important APIs/Data Structures

- `WTM_DEVICE_DESC` contributes the EGO SYS INC WaveTerminal 192M description.
- `VT1724_SUBDEVICE_WTM` is the WTM subvendor ID.
- `AK4114_ADDR`, `STAC9460_I2C_ADDR`, and `STAC9460_2_I2C_ADDR` define expected I2C addresses for the S/PDIF receiver and the two STAC codecs.
- `extern struct snd_ice1712_card_info snd_vt1724_wtm_cards[]` exposes the board-info table.

## Control Flow

The header has no executable logic. `wtm.c` consumes the constants to match the board and to route I2C traffic to the correct codec instance.

## Dependencies

It assumes `struct snd_ice1712_card_info` is declared by the including ICE1712 core headers. There are no direct include dependencies.

## Integration Points

The exported card table declaration integrates WTM support into the parent Envy24HT registry. The I2C address constants are the hardware contract for STAC codec access in `wtm.c`.

## Risks

Incorrect I2C addresses would make all mixer and rate-change operations target the wrong chip or fail. `AK4114_ADDR` is defined but not used by `wtm.c` in this file set, so future users should verify the address convention before assuming it matches other AK4114 helper code.

## Test/Build Signals

Build signals include successful inclusion by `wtm.c` and the parent board registry. Runtime signals include subvendor matching, successful reads/writes to both STAC I2C addresses, and correct ALSA controls for the WTM board.
