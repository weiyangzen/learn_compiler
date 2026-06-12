# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen2_hw_csr_data.c

## Purpose
This file binds generation-2 register-access macros into an `adf_hw_csr_ops` vtable so generic transport code can manipulate ETR/ring CSRs through function pointers instead of hard-coded register formulas.

## Important APIs/Data Structures
- Static wrappers like `read_csr_ring_head()`, `write_csr_ring_tail()`, `write_csr_int_srcsel()`, and `write_csr_ring_srv_arb_en()`.
- `build_csr_ring_base_addr()` encodes a DMA base address via `BUILD_RING_BASE_ADDR`.
- `adf_gen2_init_hw_csr_ops(struct adf_hw_csr_ops *csr_ops)`: populates the generation-specific ops table.

## Control Flow
There is no branching-heavy logic. Each wrapper forwards directly to one macro from the paired header. `adf_gen2_init_hw_csr_ops()` then stores those function pointers into the supplied ops structure in one pass.

## Dependencies
The implementation relies entirely on the macro definitions and type declarations in `adf_gen2_hw_csr_data.h`, plus the `adf_hw_csr_ops` structure definition pulled through `adf_accel_devices.h`.

## Integration Points
This vtable is the handoff point between gen2 register layout knowledge and shared ring-management code. Any code using `GET_CSR_OPS(accel_dev)` on a gen2 device will eventually execute these wrappers.

## Risks
The wrappers perform no validation on bank/ring indices or register accessibility; correctness depends on callers passing valid indices and mapped BAR addresses. Because the file is just a thin adapter layer, any macro bug in the header propagates directly into all CSR operations.

## Test/Build Signals
The function is exported with `EXPORT_SYMBOL_GPL`, indicating reuse across multiple compilation units. Build confidence comes from type-checking the `adf_hw_csr_ops` assignments and from successful downstream ring operations on gen2 hardware.
