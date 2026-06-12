# Research: sources/linux/drivers/media/pci/pluto2/Kconfig

## Purpose
This Kconfig file defines support for Pluto2 FPGA-based PCI DVB-T cards, including the Satelco Easywatch Mobile Terrestrial receiver.

## Important APIs/Data Structures
- `config DVB_PLUTO2` is a tristate option named "Pluto2 cards".
- It depends on `DVB_CORE`, `PCI`, and `I2C`.
- It selects `I2C_ALGOBIT` and `DVB_TDA1004X`.

## Control Flow
There is no runtime control flow. The option determines whether the Pluto2 PCI driver is compiled into the kernel, built as a module, or omitted.

## Dependencies
The selected bit-banged I2C algorithm matches `pluto2.c`'s `i2c_algo_bit_data` implementation. The selected TDA1004X frontend matches the file's `tda10046_attach()` path.

## Integration Points
The symbol controls the `pluto2.o` object in the local Makefile. Its help text documents that the card transports compressed MPEG data over PCI and needs a software decoder.

## Risks
The Kconfig entry covers only the core frontend dependency; tuner code in `pluto2.c` is implemented locally over I2C rather than selected as a separate tuner module. Disabling required parent subsystems prevents the option from appearing.

## Test/Build Signals
Configuration with `DVB_PLUTO2=m` should build `pluto2.ko`. Missing `I2C_ALGOBIT` or `DVB_TDA1004X` would surface as compile or link errors in `pluto2.c`.
