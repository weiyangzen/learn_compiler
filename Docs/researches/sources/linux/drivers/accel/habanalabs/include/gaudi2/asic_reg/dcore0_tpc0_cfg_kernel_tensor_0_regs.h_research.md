# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_kernel_tensor_0_regs.h

## Purpose
Defines tensor slot 0 in the direct TPC0 kernel-configuration block. The register set describes a tensor descriptor with base address, padding value, format/config word, five dimension size/stride pairs, and high-word extensions for large size or stride values.

## Important APIs/Data Structures
The API is the `mmDCORE0_TPC0_CFG_KERNEL_TENSOR_0_*` family. Together these macros form one tensor descriptor anchored around `BASE_ADDR_*`, `PADDING_VALUE`, `TENSOR_CONFIG`, `DIM_0..4_SIZE`, `DIM_0..4_STRIDE`, and the `DIM_*_SIZE_STRIDE_HIGH` extension registers. The header exports 20 address macros over the range `0x400B000`-`0x400B04C`; representative entries are `mmDCORE0_TPC0_CFG_KERNEL_TENSOR_0_BASE_ADDR_LOW`, `mmDCORE0_TPC0_CFG_KERNEL_TENSOR_0_BASE_ADDR_HIGH`, `mmDCORE0_TPC0_CFG_KERNEL_TENSOR_0_PADDING_VALUE`, `mmDCORE0_TPC0_CFG_KERNEL_TENSOR_0_TENSOR_CONFIG`, `mmDCORE0_TPC0_CFG_KERNEL_TENSOR_0_DIM_0_SIZE`, `mmDCORE0_TPC0_CFG_KERNEL_TENSOR_0_DIM_0_STRIDE`.

## Control Flow
A caller would populate base address and tensor config first, then walk dimensions 0 through 4 to install size and stride values before launching work that consumes tensor slot 0.

## Dependencies
Depends on external code that understands tensor-config bit semantics and on the kernel-launch path that binds tensor descriptors to an execution context.

## Integration Points
Integrates with TPC0 tensor setup and pairs naturally with `dcore0_tpc0_cfg_kernel_regs.h`, which carries the matching kernel launch state.

## Risks
The main risks are dimension-order mistakes, omission of the high extension registers for large descriptors, and mismatch between padding/config settings and the actual tensor memory layout.

## Test/Build Signals
Build coverage is limited to preprocessor use. Runtime evidence would come from descriptor dumps or successful kernel launches that interpret the tensor as expected.
