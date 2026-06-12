# Research: sources/linux/drivers/gpu/drm/sti/sti_hda.c

## Purpose
`sti_hda.c` implements the HD analog/component output bridge and connector. It owns supported analog modes, AWG microcode tables, upsampler coefficients, DAC power control, clock programming, and connector mode validation.

## Important APIs/Data Structures
`struct sti_hda_video_config` combines a DRM mode, AWG instruction array, instruction count, and video category. `hda_supported_modes[]` lists the accepted progressive HD/ED modes. `struct sti_hda` stores bridge state, registers, DAC-control MMIO, clocks, mode, and enable state. Bridge funcs are `sti_hda_pre_enable()`, `sti_hda_disable()`, and `sti_hda_set_mode()`.

## Control Flow
Probe allocates a bridge, maps `hda-reg` and optional `video-dacs-ctrl`, gets pixel and HD DAC clocks, registers the bridge, and adds the component. Bind finds the DAC encoder from TVOUT, attaches the bridge, creates a component connector, installs helpers, attaches the encoder, and powers down DACs initially. Mode set finds the mode in `hda_supported_modes`, derives HD DAC rate from category, and programs clock rates. Pre-enable enables clocks, selects filter category, powers up DACs, writes scaler/sampler coefficients, configures AWG mode bits, programs AWG instructions, and enables AWG. Disable clears AWG/ANC control, powers down DACs, disables clocks, and marks disabled.

## Dependencies
The file uses DRM bridge/connector helpers, component/platform/clock/MMIO APIs, and static AWG/coefficient data embedded in the file.

## Integration Points
TVOUT creates the DAC encoder and configures HDF VIP routing. HDA attaches the component connector and bridge to that encoder. Debugfs is registered from connector late registration.

## Risks
Only modes exactly equal to entries in `hda_supported_modes[]` are accepted. Some categories are explicitly rejected. DAC-control MMIO is optional, so boards without that resource rely on downstream hardware defaults. Pre-enable returns early on errors after clocks may already be enabled.

## Test/Build Signals
Runtime signals include connector mode list matching `hda_supported_modes[]`, 50 Hz clock-rounding tolerance, HDA debugfs register/AWG dumps, DAC control bits toggling, and correct HD/ED filter coefficient selection.
