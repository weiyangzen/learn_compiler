# Research: sources/linux/sound/pci/echoaudio/indigo_express_dsp.c

## Purpose
This shared file provides ExpressCard Indigo-family DSP operations used by DJx and IOx variants. It handles Express-specific sample-rate control-register bits, vmixer routing, internal clock detection, and no-ASIC behavior.

## Important APIs/Data Structures
Important functions are `set_sample_rate()`, `set_vmixer_gain()`, `update_vmixer_level()`, `detect_input_clocks()`, and `load_asic()`. It uses `INDIGO_EXPRESS_*` clock constants, `INDIGO_EXPRESS_CLOCK_MASK`, `comm_page->control_register`, `sample_rate`, and `comm_page->vmixer`.

## Control Flow
`set_sample_rate()` waits for the DSP handshake, masks out old Express clock bits, maps the requested rate to base, double-speed, or quad-related control bits, writes the control register when changed, and sends `DSP_VC_UPDATE_CLOCKS`. Vmixer changes update the saved gain matrix and `comm_page->vmixer`; `update_vmixer_level()` sends `DSP_VC_SET_VMIXER_GAIN`. Clock detection always reports internal clock, and `load_asic()` is a no-op.

## Dependencies
This file depends on `echoaudio_dsp.h` Express constants, generic DSP helpers, and card-specific init functions from `indigodjx_dsp.c` or `indigoiox_dsp.c`. It expects the including wrapper to define pipe and bus counts.

## Integration Points
`indigodjx.c` and `indigoiox.c` include this file between their tiny init file and the generic DSP layer. The generic Echoaudio vmixer restore path uses these helpers for Express variants.

## Risks
Only a fixed set of rates is accepted: 32, 44.1, 48, 64, 88.2, and 96 kHz. The code updates `sample_rate` only when the control register changes, so repeated setting of the same rate is effectively a no-op.

## Test/Build Signals
Build signals come from both DJx and IOx module compilation. Runtime validation is sample-rate programming for each accepted Express rate, rejection of unsupported rates, and correct vmixer routing.
