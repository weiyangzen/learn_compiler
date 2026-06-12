# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen2_hw_csr_data.h

## Purpose
This header defines the generation-2 ETR/ring CSR layout and the helper macros used to read, write, and encode ring-related registers.

## Important APIs/Data Structures
- Register offsets such as `ADF_RING_CSR_RING_CONFIG`, `ADF_RING_CSR_RING_HEAD`, and `ADF_RING_CSR_INT_COL_CTL`.
- Layout constants like `ADF_RING_BUNDLE_SIZE` and interrupt source-select masks.
- Access macros including `READ_CSR_RING_HEAD`, `WRITE_CSR_RING_BASE`, `WRITE_CSR_INT_SRCSEL`, and `WRITE_CSR_RING_SRV_ARB_EN`.
- Declaration of `adf_gen2_init_hw_csr_ops()`.

## Control Flow
The file is declarative. The only control-flow-like behavior appears inside multi-statement macros, especially `WRITE_CSR_RING_BASE` and `WRITE_CSR_INT_SRCSEL`, which split a 64-bit base or program two source-select registers in sequence.

## Dependencies
It includes `linux/bitops.h` and `adf_accel_devices.h` for bit helpers, DMA address types, and CSR access primitives such as `ADF_CSR_RD`/`ADF_CSR_WR`.

## Integration Points
The macros here are consumed by `adf_gen2_hw_csr_data.c`, and the constants define the contract that generic ring-management code expects when operating on gen2 hardware through the CSR ops table.

## Risks
Because these are macros, they inherit all caller-side typing and side-effect sensitivity. Incorrect bank/ring indices or unmapped CSR bases will fail at runtime. The ring-base encoding macro hard-codes the hardware-specific address packing scheme, so subtle layout changes would break queue programming.

## Test/Build Signals
Kernel build integration is visible through the register-access macro style and the header’s exported initializer declaration. Practical verification comes from successful queue setup, interrupt programming, and ring service arbitration on gen2 parts.
