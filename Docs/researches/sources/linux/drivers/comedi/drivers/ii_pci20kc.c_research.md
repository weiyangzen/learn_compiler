# Research: sources/linux/drivers/comedi/drivers/ii_pci20kc.c

## Purpose
This file implements a legacy Comedi driver for the Intelligent Instrumentation PCI-20001C carrier board and its plug-in AI/AO modules. It supports optional onboard DIO on `-2A` carriers and dynamically instantiates subdevices based on module IDs.

## Important APIs/data structures
- Register macros encode both carrier registers and module-local AI/AO register maps.
- `ii20k_module_iobase()` computes per-module MMIO offsets from subdevice index.
- `ii20k_init_module()` identifies installed modules and turns each slot into `AO`, `AI`, or `UNUSED`.
- `ii20k_ai_setup()` programs settling time, chanlist, and scan reset for the AI module.
- `ii20k_dio_config()`, `ii20k_dio_insn_config()`, and `ii20k_dio_insn_bits()` manage four 8-bit DIO ports on capable carriers.

## Control flow
Unlike the PCI auto-config drivers, this file uses `attach()` with a manually supplied physical memory base. `ii20k_attach()` validates the address, reserves the memory window, remaps it, reads the carrier ID, determines whether onboard DIO exists, allocates four subdevices, and then initializes up to three module slots plus the optional DIO bank.

AO writes select the module-local I/O base, convert offset-binary values to two’s complement with `comedi_offset_munge()`, write LSB/MSB bytes, and strobe the channel. AI reads call `ii20k_ai_setup()`, trigger software conversion via the pacer reset register, poll `ii20k_ai_eoc()`, read the sample, and munge it back to offset binary. DIO configuration is port-granular: an insn on any channel affects the whole 8-bit port containing that channel.

## Dependencies
- Linux MMIO mapping and memory region APIs.
- Core Comedi legacy driver APIs.
- Comedi helper `comedi_offset_munge()` for signed/offset-binary translation.

## Integration points
- Registered through `module_comedi_driver(ii20k_driver)`.
- Integrates with module-specific Comedi subdevices discovered at runtime rather than a fixed layout.
- Uses `comedi_alloc_subdev_readback()` for AO-capable add-on modules.

## Risks
- Manual memory-base configuration is required; bad configuration fails attach early.
- IRQ support is documented as “not-used,” so all data paths are synchronous.
- The module layout is entirely hardware-ID driven; unsupported or unexpected module IDs become `COMEDI_SUBD_UNUSED`.
- DIO direction programming is port-wide and order-sensitive.

## Test/build signals
- Header status is `works`.
- The file has explicit hardware-ID checks for both carrier and modules, which provides some defensive attach-time validation.
- No embedded tests exist; correctness depends on matching real module IDs and the legacy memory mapping assumptions.
