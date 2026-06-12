# Research: sources/linux/drivers/media/pci/pt3/Kconfig

## Purpose
This Kconfig file defines support for Earthsoft PT3 PCIe cards.

## Important APIs/Data Structures
- `config DVB_PT3` is a tristate option named "Earthsoft PT3 cards".
- It depends on `DVB_CORE`, `PCI`, and `I2C`.
- It selects `DVB_TC90522`, `MEDIA_TUNER_QM1D1C0042`, and `MEDIA_TUNER_MXL301RF` when media subdriver autoselection is enabled.

## Control Flow
There is no runtime flow. The option decides whether the PT3 driver can be built as built-in code, a module, or not at all.

## Dependencies
The selected subdrivers match the four-frontend setup in `pt3.c`: TC90522 demods, QM1D1C0042 satellite tuners, and MXL301RF terrestrial tuners.

## Integration Points
The symbol controls the `earth-pt3.o` module target in the local Makefile, which combines `pt3.c`, `pt3_i2c.c`, and `pt3_dma.c`.

## Risks
Autoselect-disabled configurations need manual subdriver selection. The driver requires PCIe hardware with supported firmware/interface version, which Kconfig cannot validate.

## Test/Build Signals
`DVB_PT3=m` should build the `earth-pt3` module. Missing selected subdrivers typically appears at runtime as failed frontend/tuner module probes.
