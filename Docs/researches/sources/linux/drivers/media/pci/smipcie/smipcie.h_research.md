# Research: sources/linux/drivers/media/pci/smipcie/smipcie.h

## Purpose
This header defines the SMI PCIe register map, interrupt bits, software-I2C masks, board configuration structure, per-port/per-device state, MMIO helper macros, and IR function prototypes.

## Important APIs/data structures
- Register bases cover MSI, system control, IR, I2C A/B, DTV/ATV ports, AES, DMA ports, and TS/IR buffers.
- Interrupt bits include DMA channel completion for ports A/B and `IR_X_INT`, with `ALL_INT` for masking.
- `struct smi_cfg_info` describes board type, display name, TS DMA channel availability, frontend type, and RC keymap.
- `struct smi_port` stores DMA register offsets, coherent buffer addresses, DVB demux/adapter/net state, frontend pointer, I2C clients, and feed user count.
- `struct smi_dev` owns PCI/MMIO state, two TS ports, two I2C adapters, two bit-bang descriptors, and one IR state block.
- `smi_read`, `smi_write`, `smi_set`, and `smi_clear` perform MMIO access using a local `dev` variable.

## Control flow
The header has no runtime flow. It supplies the constants and layouts that `smipcie-main.c` and `smipcie-ir.c` use for initialization, DMA, interrupt, I2C, DVB, and IR handling.

## Dependencies
It includes Linux I2C, I2C algobit, PCI, DMA mapping, workqueue, rc-core, and DVB demux/frontend/network headers. The board frontend constants align with attach logic in `smipcie-main.c`.

## Integration points
Both SMI source files include this header. PCI ID table entries select `struct smi_cfg_info` instances whose values drive port attach, frontend attach, DMA interrupt masks, and IR keymap selection. The Makefile include paths support frontend/tuner headers used alongside this header.

## Risks
MMIO macros assume a local variable named `dev`; misuse in functions with a different pointer name would fail or access wrong memory. `DMA_PORTC_CONTROL_REG_BASE` and `DMA_PORTD_CONTROL_REG_BASE` share the same value, which may be intentional unused hardware coverage or a latent typo. Register constants are hardware ABI; incorrect edits can break all runtime paths.

## Test/build signals
Build failures surface quickly because both `.c` files include the header. Runtime validation includes successful hardware reset, I2C transfers, DMA interrupts, IR interrupts, and frontend attach. Register-map mistakes show up as no interrupts, failed I2C probing, or absent TS data.
