# Research: sources/linux/drivers/media/tuners/tda827x.c

## Purpose
This file implements Philips TDA827X/TDA827XA silicon tuners as an attach-style DVB tuner driver. It supports digital and analog tuning, runtime version probing, optional board callbacks, LNA control, sleep/init, and frequency/bandwidth reporting.

## Important APIs/Data Structures
- `struct tda827x_priv` stores I2C address, adapter, optional config, analog IF selector state, and cached frequency/bandwidth.
- `tda827x_table`, `tda827xa_dvbt`, `tda827xa_dvbc`, and `tda827xa_analog` map frequency ranges to PLL/filter parameters.
- `tuner_transfer()` wraps I2C transfers with frontend gate open/close.
- Separate tuner ops exist for old `tda827xo_tuner_ops` and newer `tda827xa_tuner_ops`.
- `tda827x_probe_version()` reads one byte and switches callbacks/table behavior to TDA827X or TDA827XA.

## Control Flow
Attach allocates state and initially installs TDA827X-style ops whose init/sleep paths first call version probing. Version probing updates ops for TDA827XA or finalizes TDA827X callbacks and optional AGC callback pointers. Digital tuning computes IF by bandwidth, finds a table row by RF frequency, computes PLL divider `N`, writes tuner programming bytes, waits, then applies charge-pump correction. Analog tuning first selects IF by V4L2 standard, computes PLL settings from analog frequency units, writes several staged register sequences, waits for lock/AGC, and caches frequency. TDA827XA paths add LNA-gain switching and AGC gain reads.

## Dependencies
The file depends on `tda827x.h`, `tda8290.h` LNA config values, Linux I2C and delay APIs, DVB frontend cache, V4L2 analog parameters, and optional frontend callbacks/gates.

## Integration Points
`tda827x_attach()` is exported for bridge drivers and for `tda8290.c` when a TDA8275 or TDA8275A tuner is found behind the analog demod bridge. The optional config supplies board init/sleep callbacks, LNA mode, switch address, and AGC callback hook.

## Risks
Initial ops mutate themselves after version probing, so callers that bypass init/sleep may observe old ops longer than expected. Many I2C writes in analog paths ignore return values. LNA control depends on board-specific callbacks and switch addresses. Frequency unit conversions differ between digital, analog TV, and radio paths and are easy to break.

## Test/Build Signals
Build signals include exported `tda827x_attach()`. Runtime signals include successful version probe, correct tuner name after probe, successful digital tune across DVB-T/C bandwidths, analog standard selection, LNA gain switching where configured, and clean release of `fe->tuner_priv`.
