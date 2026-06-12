# Research: sources/linux/drivers/media/pci/bt8xx/bttvp.h

## Purpose
Private bttv header that centralizes internal constants, data structures, helper macros, and cross-file prototypes for the core bttv implementation.

## Important APIs/Data Structures
Defines format flags, RISC slot offsets, resource bits, raw/VBI dimensions, crop limits, timeouts, and register access macros `btwrite()`, `btread()`, `btand()`, `btor()`, and `btaor()`. Key structures include `bttv_tvnorm`, `bttv_format`, `bttv_ir`, `bttv_geometry`, `bttv_buffer`, `bttv_buffer_set`, `bttv_vbi_fmt`, `bttv_crop`, `bttv_pll_info`, `bttv_suspend_state`, and the central `struct bttv`.

## Control Flow
The header itself defines no runtime flow, but its prototypes describe the internal flow among modules: RISC generation/activation, VBI format handling, subdevice management, I2C init/fini, input setup, resource allocation, GPIO tracking, IRQ register initialization, and device lookup through `to_bttv()`.

## Dependencies
Includes kernel types, waits, I2C, PCI, input, mutex, scatterlist, device, MMIO, V4L2 controls/file handles, videobuf2 DMA-SG, tveeprom, rc-core, I2C IR, tea575x, Bt848 registers, the public `bttv.h`, and `btcx-risc.h`.

## Integration Points
Included by the bttv implementation files as the shared private contract. It connects `bttv-driver.c`, `bttv-risc.c`, `bttv-vbi.c`, `bttv-i2c.c`, `bttv-gpio.c`, and `bttv-input.c` through common state and prototypes.

## Risks
`struct bttv` is large and cross-cutting; field layout changes affect IRQ, streaming, I2C, GPIO, radio, suspend, and card setup code at once. Register access macros assume a local variable named `btv`, which can hide dependencies and miscompile if used in the wrong scope. State fields are protected by different locks (`lock`, `s_lock`, `gpio_lock`), so adding users without respecting those ownership rules can create races. The shown `#endif` placement and trailing declarations must remain syntactically coherent for all include contexts.

## Test/Build Signals
Build validation is full bttv compilation with all included media subsystems. Runtime validation is indirect: successful probe, streaming, VBI, GPIO, I2C, IR, radio, suspend/resume, and unload all exercise this private contract.
