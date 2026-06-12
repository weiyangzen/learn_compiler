# Research: sources/linux/sound/pci/oxygen/se6x.c

## Purpose
This file is the Studio Evolution SE6X PCI driver. It supplies a minimal `oxygen_model` for a CMI8787 board using PCM1792A DACs and PCM1804 ADCs.

## Important APIs/Data Structures
Important data includes the module parameters, `se6x_ids` PCI table, and `model_se6x`. Model callbacks include `se6x_init()`, `se6x_control_filter()`, empty cleanup/parameter callbacks, and `se6x_adjust_dac_routing()`.

## Control Flow
Probe enters `se6x_probe()`, applies the per-card enable/index/id arrays, then calls `oxygen_pci_probe()` with `se6x_get_model()`. The model init sets GPIO output bits and registers component strings. The control filter hides common master playback volume/mute controls because this board has no driver-controlled DAC volume/mute.

## Dependencies
It depends on the common Oxygen probe, PCM, mixer, PM, and shutdown helpers, plus ALSA PCI module infrastructure. Hardware interaction uses `oxygen_set_bits16()` and routing constants from `oxygen_regs.h`.

## Integration Points
The file integrates with the common library through `oxygen_pci_probe()` and with the mixer through `control_filter` and `adjust_dac_routing`. The PCI driver uses shared `oxygen_pci_pm` and `oxygen_pci_shutdown`.

## Risks
The SE6X model exposes multiple capture channels and custom DAC routing; a wrong `device_config` would create incorrect ALSA PCMs. Empty codec parameter callbacks assume external hardware or microcontroller behavior remains valid.

## Test/Build Signals
Build signal is successful `snd-se6x` module linking. Runtime signals include SE6X PCI matching, ALSA card registration, hidden master controls, and stereo playback routed to both PCM1792A DACs as intended.
