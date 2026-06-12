# Research: sources/linux/arch/arm/mach-sa1100/include/mach/h3xxx.h

## Purpose
This header defines Compaq iPAQ H3100/H3600 board-level addresses, GPIO numbering, and extended GPIO semantics on top of the SA1100 core. It also advertises board init entry points used elsewhere in the platform code.

## Important APIs/Data Structures
Important definitions are the physical and virtual banks (`H3600_*_PHYS`, `H3600_*_VIRT`), shared gpiolib numbers like `H3XXX_GPIO_*`, extended GPIO offsets under `H3XXX_EGPIO_BASE`, and function prototypes `h3xxx_map_io()` and `h3xxx_mach_init()`. The EGPIO names encode power, reset, LCD, audio, and option-pack controls.

## Control Flow
The header is declarative; runtime flow happens in consumers that use the constants to map sleeves, toggle option-pack power, or attach device drivers to fixed GPIOs. The prototypes indicate a classic ARM machine setup split between `map_io` and machine-init phases.

## Dependencies
It depends on `hardware.h` for `GPIO_MAX` and on the generic SA1100 chip-select constants for bank derivation. Consumers also need matching board implementation code that provides the declared init functions.

## Integration Points
This file bridges generic SA1100 support with H3xxx-specific device, sleeve, and power-management code. The virtual mapping constants let external drivers know where option-pack and EGPIO windows appear in the kernel VA space.

## Risks
These controls touch power rails, reset lines, and external expansion hardware, so incorrect polarity assumptions can break boot or damage attached option packs. The mixed use of physical, virtual, and logical GPIO numbering also makes integration mistakes easy.

## Test/Build Signals
Successful builds require any H3xxx board files to compile against these constants and provide the declared init functions. Runtime validation would include correct LCD, RS232, option-pack, and audio power sequencing on H3100/H3600 devices.
