# Research: sources/linux/drivers/crypto/intel/qat/qat_common/qat_crypto.h

## Purpose
This header defines QAT crypto instance state and the per-request structure used by the QAT symmetric algorithm layer to carry firmware requests, buffers, callbacks, and IV state.

## Important APIs / Data Structures
- `struct qat_crypto_instance` stores the four transport rings, owner device, list linkage, state, refcount, and backlog queue.
- `struct qat_crypto_request` wraps `struct icp_qat_fw_la_bulk_req`, request context pointers, buffer descriptors, completion callback, IV storage, and encryption direction.
- `adf_hw_dev_has_crypto()` validates that symmetric crypto, asymmetric crypto, and authentication capabilities are all present.

## Control Flow
This header mainly provides structure definitions. Callers allocate `struct qat_crypto_request` as request-private state, populate the embedded firmware request and callback fields, and route it through rings owned by `struct qat_crypto_instance`.

## Dependencies
- Linux crypto headers for AES and request types.
- QAT firmware request definitions in `icp_qat_fw_la.h`.
- Backlog and buffer helper types from `qat_algs_send.h` and `qat_bl.h`.

## Integration Points
- Shared by QAT symmetric and asymmetric algorithm implementations and by the service-layer code that provisions instances.
- The capability helper consumes hardware masks initialized by device-specific hardware-data files.

## Risks
- The header couples request layout to QAT firmware structures; any mismatch affects DMA payload formatting.
- The inline capability helper requires all three capability bits, so partial-feature SKUs are intentionally rejected by crypto users.

## Test / Build Signals
- Primarily compile-time integration with the QAT algorithm stack.
- Breakage typically appears as structure-size mismatches, missing type definitions, or capability-gating regressions at service startup.
