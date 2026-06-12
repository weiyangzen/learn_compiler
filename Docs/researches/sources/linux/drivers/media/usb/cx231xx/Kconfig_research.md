# Research: sources/linux/drivers/media/usb/cx231xx/Kconfig

## Purpose
This Kconfig file declares Conexant cx231xx USB video capture support and optional remote-control, ALSA audio, and DVB/ATSC modules.

## Important APIs/data structures
Main symbol `VIDEO_CX231XX` enables the base V4L2 driver. Optional symbols are `VIDEO_CX231XX_RC`, `VIDEO_CX231XX_ALSA`, and `VIDEO_CX231XX_DVB`. The base driver selects tuner, tveeprom, vb2 vmalloc, cx25840, and cx2341x support. DVB selects several demodulator and tuner drivers under media subdriver autoselect.

## Control flow
Configuration determines which objects in the cx231xx Makefile are built. Optional symbols add RC object code to the base module or build separate ALSA/DVB modules.

## Dependencies
The base driver depends on VIDEO_DEV, I2C, and I2C_MUX. RC depends on a compatible RC_CORE configuration. ALSA depends on SND. DVB depends on DVB_CORE.

## Integration points
The local Makefile consumes these symbols to build `cx231xx.o`, `cx231xx-alsa.o`, and `cx231xx-dvb.o`.

## Risks
The RC dependency permits either built-in RC core or RC core tied to the base module; changing it can create impossible link combinations. DVB autoselect lists many possible frontend dependencies, so board support can regress if a select is removed.

## Test/build signals
Build matrices should cover base-only, RC enabled, ALSA module, and DVB module. Expected outputs are `cx231xx.ko`, optionally `cx231xx-alsa.ko`, and optionally `cx231xx-dvb.ko`.
