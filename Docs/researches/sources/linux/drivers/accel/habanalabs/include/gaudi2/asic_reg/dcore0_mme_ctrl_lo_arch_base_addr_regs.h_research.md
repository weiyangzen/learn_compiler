# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_base_addr_regs.h

## Purpose
This header defines the base-address descriptor registers for the low MME control block. It gives symbolic names for the low/high halves of four memory endpoints: `COUT1`, `COUT0`, `A`, and `B`.

## Important APIs/Data Structures
The API surface is the eight `mmDCORE0_MME_CTRL_LO_ARCH_BASE_ADDR_*` macros, arranged as four 64-bit addresses split into low/high words at 0x40CB008 through 0x40CB024. The effective data structure is a descriptor table of tensor/output base pointers rather than code-level types.

## Control Flow
Control flow is descriptor setup only: software writes the address halves here first, then combines them with tensor shape, non-tensor, and AGU registers before issuing an MME command through the top-level control registers.

## Dependencies
There are no C dependencies besides the include guard. Semantically it depends on matching tensor and AGU headers so that the base addresses align with the stride/offset metadata programmed elsewhere in the same descriptor region.

## Integration Points
This file integrates directly with the listed tensor headers, the AGU lane headers, and the command/status definitions in `dcore0_mme_ctrl_lo_regs.h` and `dcore0_mme_ctrl_lo_masks.h`.

## Risks
The obvious risk is low/high-half mismatch, which would redirect DMA-like accesses to the wrong physical address. Another risk is swapping `A`, `B`, `COUT0`, and `COUT1` because the registers are adjacent and similarly named.

## Test/Build Signals
Build signal is macro resolution only. Useful runtime signals are descriptor dumps showing coherent 64-bit addresses across low/high halves and successful MME transactions to the intended tensor/output buffers.

