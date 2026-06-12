# Research: sources/linux/drivers/media/dvb-frontends/mxl5xx_regs.h

## Purpose
This header defines MaxLinear Hydra memory-mapped register addresses, offsets, TS/XPT control registers, PID table bases, and helper macros used by the MxL5xx driver. It is the low-level address map for firmware control, status reads, firmware download, demod/tuner status, and transport-stream configuration.

## Important APIs/Data Structures
Important macros include CPU/reset/clock registers, firmware download signature and heartbeat addresses, firmware version and temperature registers, demod/tuner status base addresses, `HYDRA_DMD_STATUS_OFFSET()` and `HYDRA_TUNER_STATUS_OFFSET()`, demod metric offsets for lock, standard, symbol rate, FEC, SNR, frequency offset, BER/PER counters, tuner enable completion, status lock/unlock macros, TS control base addresses, PID table bases, XPT NCO/BERT/debug registers, and AFE/DFE debug registers.

## Control Flow
The file has no executable flow. Its `HYDRA_DEMOD_STATUS_LOCK` and `HYDRA_DEMOD_STATUS_UNLOCK` macros expand into `write_register()` calls in the including C file, so they participate directly in status critical sections.

## Dependencies
It assumes the including translation unit provides `write_register()` and Hydra boolean values such as `MXL_YES`/`MXL_NO` from `mxl5xx_defs.h`. It is tightly coupled to the exact hardware/firmware register map.

## Integration Points
`mxl5xx.c` uses these addresses to reset hardware modules, download firmware, poll heartbeat, configure TS muxing, enable tuners, read lock/CNR/BER/strength metrics, configure crystal settings, and handle SKU/version discovery. These macros are not a public board-driver API.

## Risks
Hard-coded numeric addresses are brittle and difficult to validate without hardware. Typos in register names or offsets can create silent misconfiguration. The status lock macros hide function calls inside register-like syntax, which can obscure failure handling and side effects. Duplicate heartbeat/version definitions suggest vendor-map overlap and require caution during cleanup.

## Test/Build Signals
Build signals are limited to successful macro expansion in `mxl5xx.c`. Runtime signals include firmware heartbeat changes, correct version reads, successful tuner enable completion, stable demod status snapshots after lock/unlock writes, and expected transport output after TS register programming.
