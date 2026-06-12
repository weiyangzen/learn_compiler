# Research: sources/linux/include/linux/firmware/cirrus/cs_dsp.h

## Purpose
This header defines the Cirrus DSP firmware/control framework for ADSP1, ADSP2, and Halo DSP cores.

## Important APIs/Data Structures
Core structures include `cs_dsp_region`, `cs_dsp_alg_region`, `cs_dsp_coeff_ctl`, `cs_dsp_ops`, `cs_dsp_client_ops`, `cs_dsp`, `cs_dsp_wseq`, and `cs_dsp_chunk`. APIs cover DSP initialization, power up/down, run/stop/remove, DSP clock setup, error reporting, debugfs setup, coefficient control read/write, raw memory word/block access, algorithm-region lookup, write-sequence helpers, chunk bit packing, and hibernation.

## Control Flow
Client drivers initialize a `cs_dsp`, provide register/memory operations, power firmware up with wmfw/bin data, run the DSP, access coefficient controls, and power down or remove on teardown. Chunk and write-sequence helpers encode firmware data into register operations.

## Dependencies
It includes bit, device, firmware, list, and regmap headers and depends on firmware loading plus register-map I/O.

## Integration Points
Cirrus audio codec drivers, firmware blob loading, debugfs, regmap-backed DSP memories, ALSA/control paths, and coefficient metadata from wmfw/bin files integrate through this API.

## Risks
DSP word sizes are 24-bit while host buffers are wider, so packing/padding errors can corrupt firmware state. Power sequencing, acknowledged controls, and locking around coefficient access are correctness-sensitive.

## Test/Build Signals
Build signals include Cirrus codec/DSP drivers and KUnit utilities. Runtime signals include firmware boot, control read/write, acknowledged control timeout behavior, debugfs data access, bus-error handling, and hibernation/resume.
