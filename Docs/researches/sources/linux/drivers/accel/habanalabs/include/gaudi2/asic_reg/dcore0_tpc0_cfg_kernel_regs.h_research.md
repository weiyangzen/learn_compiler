# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_kernel_regs.h

## Purpose
Defines the main TPC0 kernel-configuration register bank. The layout reads like a kernel launch descriptor with instruction base address, five-dimensional TID geometry, kernel config and identity words, a 32-entry SRF payload area, and high-word extensions for large TID values.

## Important APIs/Data Structures
The core API is the `mmDCORE0_TPC0_CFG_KERNEL_*` family. Important substructures are the base-address pair, the `TID_BASE_DIM_*` and `TID_SIZE_DIM_*` arrays, `KERNEL_CONFIG`, `KERNEL_ID`, `KERNEL_ID_INC`, the `SRF_0..31` window, and the `TID_BASE_SIZE_HIGH_DIM_*` extension registers. The header exports 53 address macros over the range `0x400B508`-`0x400B5D8`; representative entries are `mmDCORE0_TPC0_CFG_KERNEL_KERNEL_BASE_ADDRESS_LOW`, `mmDCORE0_TPC0_CFG_KERNEL_KERNEL_BASE_ADDRESS_HIGH`, `mmDCORE0_TPC0_CFG_KERNEL_TID_BASE_DIM_0`, `mmDCORE0_TPC0_CFG_KERNEL_TID_SIZE_DIM_0`, `mmDCORE0_TPC0_CFG_KERNEL_TID_BASE_DIM_1`, `mmDCORE0_TPC0_CFG_KERNEL_TID_SIZE_DIM_1`.

## Control Flow
Typical setup is: program the kernel base address, configure per-dimension TID base and size for dimensions 0 through 4, write config and identity state, populate the SRF payload, then hand off to the execution path that consumes the descriptor.

## Dependencies
Depends on the surrounding TPC execution path to interpret config bits and SRF payloads. It also fits alongside the tensor and top-level CFG headers in the same hardware block.

## Integration Points
Integrates directly with Gaudi2 TPC kernel dispatch. Higher-level command builders likely serialize a software launch descriptor into this register bank.

## Risks
The flat macro namespace provides no type safety across dimensions or SRF indices. Common failure modes would be dimension-order mistakes, split low/high address bugs, or SRF slot mismatches.

## Test/Build Signals
Compile-time coverage is minimal. The best signal is correct kernel launch behavior and sensible descriptor dumps after writes to the kernel bank.
