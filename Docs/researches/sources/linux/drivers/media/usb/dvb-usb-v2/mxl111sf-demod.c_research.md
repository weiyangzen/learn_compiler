# Research: sources/linux/drivers/media/usb/dvb-usb-v2/mxl111sf-demod.c

## Purpose
This file implements the internal MaxLinear MxL111SF DVB-T demodulator frontend. It translates DVB frontend operations into MXL register reads/writes supplied by the parent USB driver.

## Important APIs/Data Structures
`struct mxl111sf_demod_state` holds the shared `mxl111sf_state`, demod configuration callbacks, and embedded `struct dvb_frontend`. Helper APIs wrap callback access: `mxl111sf_demod_read_reg()`, `mxl111sf_demod_write_reg()`, and `mxl111sf_demod_program_regs()`. Public attachment is `mxl111sf_demod_attach()`. `mxl111sf_demod_ops` exposes DVB-T capabilities, tune settings, status, signal strength, BER, SNR, uncorrected blocks, and frontend parameter reporting.

## Control Flow
Attach allocates state, copies frontend ops, and stores `demodulator_priv`. `set_frontend` first asks the tuner to tune, applies a small PHY PLL patch, resets IRQ status, and delays for hardware settling. Status reads collect RS, TPS, sync, and FEC lock bits and map them to DVB `FE_HAS_*` flags. `get_frontend` reads TPS fields from registers to fill modulation, code rate, FFT mode, guard interval, hierarchy, frequency, and bandwidth.

## Dependencies
The file depends on `mxl111sf-demod.h`, `mxl111sf-reg.h`, DVB frontend types, and the parent driver's register callback implementations. It uses register constants for TPS, lock, SNR, BER, and PER fields.

## Integration Points
`mxl111sf.c` calls `mxl111sf_demod_attach()` for DVB-T-capable device profiles and passes callbacks backed by USB control transfers. The tuner attached later contributes RF tuning and cached bandwidth/frequency access.

## Risks
BER and SNR calculations are compiled to zero unless `MXL111SF_DEMOD_ENABLE_CALCULATIONS` is enabled; the file comments warn that floating point style calculations broke some architectures. Several hardware capabilities are behind `#if 0`, so behavior is intentionally partial. Lock flags may include false-positive FEC lock comments.

## Test/Build Signals
Build signals include successful linkage of `mxl111sf_demod_attach()` when `CONFIG_DVB_USB_MXL111SF` is enabled. Runtime validation should check DVB-T tuning, frontend status transitions, TPS reporting, `read_ucblocks()` scaling, and signal-strength behavior across QPSK/16QAM/64QAM.
