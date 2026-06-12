# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen4_hw_csr_data.h

## Purpose
This header defines the generation-4 ETR/ring CSR layout, address-packing scheme, and access macros used by the gen4 CSR ops layer.

## Important APIs/Data Structures
- Register offsets for ring config/base/head/tail, multiple ring status registers, interrupt registers, exception registers, and service arbitration.
- Address-layout constants like `ADF_RING_CSR_ADDR_OFFSET` and `ADF_RING_BUNDLE_SIZE`.
- Access macros for every CSR category plus `READ_CSR_RING_BASE`/`WRITE_CSR_RING_BASE`.
- Inline helper `read_base()` to fetch non-contiguous lower/upper base registers.
- Declaration of `adf_gen4_init_hw_csr_ops()`.

## Control Flow
The header is declarative except for macro bodies and `read_base()`. `WRITE_CSR_RING_BASE` splits a DMA address into upper/lower halves after applying the gen4 address offset, while `read_base()` reconstructs the 64-bit base from discontiguous registers.

## Dependencies
It uses `linux/bitops.h` and `adf_accel_devices.h` for DMA types, bit helpers, and CSR read/write primitives.

## Integration Points
These definitions are the canonical register contract for gen4 queue management. The macros are consumed by `adf_gen4_hw_csr_data.c`, and the constant layout assumptions also matter to any debugging or migration code that reasons about ring state.

## Risks
The header bakes in a different address transformation from gen2: `BUILD_RING_BASE_ADDR()` shifts and then shifts back by 6. Any misunderstanding of that encoding would corrupt ring programming. The macros also depend on caller discipline because they evaluate arguments in-line.

## Test/Build Signals
Kernel build-time integration is straightforward through the initializer declaration and CSR macro usage. Functional signals come from correct ring state save/restore, interrupt programming, and exception/status inspection on gen4 hardware.
