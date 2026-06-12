# Research: sources/linux/drivers/media/pci/pt1/Kconfig

## Purpose
This Kconfig file defines support for Earthsoft PT1 PCI DVB cards.

## Important APIs/Data Structures
- `config DVB_PT1` is a tristate option named "PT1 cards".
- It depends on `DVB_CORE`, `PCI`, and `I2C`.
- With media subdriver autoselection, it selects `DVB_TC90522`, `DVB_PLL`, and `MEDIA_TUNER_QM1D1B0004`.

## Control Flow
There is no runtime control flow. The option controls whether the Earthsoft PT1/PT2 driver can be built.

## Dependencies
The selected demod/tuner drivers match module probes in `pt1.c`: TC90522 demods, DVB PLL terrestrial tuners, and QM1D1B0004 satellite tuners.

## Integration Points
The symbol controls the `earth-pt1.o` target in the local Makefile. The help text notes that the card sends compressed MPEG data over PCI without onboard MPEG decoding.

## Risks
If autoselect is disabled, missing demod/tuner modules cause frontend initialization failures even though the core PT1 driver builds. The prompt says PT1 cards, but the implementation also handles PT2 via PCI IDs and clock selection.

## Test/Build Signals
`DVB_PT1=m` should build the `earth-pt1` module. Runtime probe success depends on the selected frontend/tuner modules being available for `dvb_module_probe()`.
