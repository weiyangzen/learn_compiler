# Research: sources/linux/sound/soc/intel/avs/control.h

## Purpose
Declares AVS topology control data and ALSA control callback entry points.

## Important APIs/data structures
Defines `struct avs_control_data` with a topology control ID and per-channel cached values, plus prototypes for volume and mute get/put/info callbacks.

## Control flow
No runtime control flow exists in the header; it supplies the ABI used by topology parsing and `control.c`.

## Dependencies
Depends on ALSA control types and ASoC topology channel limit `SND_SOC_TPLG_MAX_CHAN`.

## Integration points
Included by AVS topology/control code to attach these callbacks to mixer controls. The struct layout must match how topology private data is allocated and initialized.

## Risks
Changing `avs_control_data` would affect topology-created control private data. The fixed value array size means DSP channel counts must be capped before copying.

## Test/build signals
Build signals are compiler agreement with `control.c` and topology users. Runtime validation is through mixer controls using these callbacks.
