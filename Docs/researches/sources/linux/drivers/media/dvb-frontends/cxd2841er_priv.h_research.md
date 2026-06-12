# Research: sources/linux/drivers/media/dvb-frontends/cxd2841er_priv.h

## Purpose
Private CXD2841ER-family definitions shared inside the driver implementation. It centralizes internal I2C target selectors, supported chip IDs, DVB-S polling interval, CNR lookup row shape, and DVB-T2 profile selection.

## Important APIs/Data Structures
`I2C_SLVX` and `I2C_SLVT` identify the demodulator register target domains. Chip ID macros cover CXD2837ER, CXD2838ER, CXD2841ER, CXD2843ER, and CXD2854ER. `struct cxd2841er_cnr_data` maps a raw register value to `cnr_x1000`. `enum cxd2841er_dvbt2_profile_t` represents any/base/lite profile selection.

## Control Flow
This header has no executable flow. It provides constants consumed by probe, identification, monitor, and tuning code. Driver logic reads chip IDs and compares against these macros, picks the correct I2C target, and uses profile enum values when configuring or interpreting DVB-T2 operation.

## Dependencies
It is self-contained apart from fixed-width kernel integer types expected through including translation units. It is intended to be included only by CXD2841ER implementation files, not by external card drivers.

## Integration Points
The definitions connect register-level code to model detection and modulation-specific monitor paths. The CNR table shape is an integration point between raw signal-quality registers and DVB statistics conversion.

## Risks
Wrong chip ID constants or target selectors would misidentify hardware or write to the wrong register bank. The private enum values need to stay aligned with implementation assumptions for DVB-T2 base/lite handling.

## Test/Build Signals
Compile signals are internal driver users resolving these symbols. Runtime signals include successful chip identification, valid CNR reporting, and expected DVB-T2 profile behavior on hardware variants.
