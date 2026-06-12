# Research: sources/linux/include/linux/mtd/sh_flctl.h

## Purpose
Defines register offsets, bitfields, ECC result types, controller state, and platform data for the SuperH/Renesas FLCTL NAND controller.

## Important APIs/data structures
Register macros derive offsets from `struct sh_flctl.reg` for command, address, data, DMA, timing, FIFO, ECC, and hold-control registers. Bit macros cover common control, clock pulse choices, command control, interrupt/DMA, translation, ECC status, and timeout. `enum flctl_ecc_res_t` describes ECC outcomes. `struct sh_flctl` stores register base, FIFO, MTD/NAND chip, page size, erase adder, hold state, FIFO callbacks, DMA channels, status fields, and private data. `struct sh_flctl_platform_data` supplies partition/parser/behavior flags, timing, and callbacks. `mtd_to_flctl()` converts MTD to controller state.

Local declaration scan: 76 macros, 10 struct declarations, 1 enum declarations. Notable declarations include structs `dma_chan`, `sh_flctl`, `nand_chip`, `platform_device`, `dev_pm_qos_request`, `dma_chan`; enums `flctl_ecc_res_t`.

## Control flow
The FLCTL driver programs command/address/control registers, optionally uses DMA, waits for translation/FIFO/ECC status, and maps platform timing/partition data into raw NAND registration.

## Dependencies
Includes `linux/mtd/rawnand.h` and uses DMA channel forward declarations plus kernel resource and platform concepts. Direct include scan: `<linux/completion.h>`, `<linux/mtd/mtd.h>`, `<linux/mtd/rawnand.h>`, `<linux/mtd/partitions.h>`, `<linux/pm_qos.h>`.

## Integration points
Connects Renesas/SuperH NAND controller hardware to raw NAND and MTD partition registration.

## Risks
Register bitfields encode timing and bus width; mistakes can break command cycles. FIFO/DMA paths must keep buffer ownership consistent. ECC result interpretation controls whether reads are reported corrected or failed.

## Test/build signals
Build signals include SH FLCTL controller builds. Runtime signals include ID reads, FIFO/DMA transfers, ECC correction/failure reporting, and partition parser results.
