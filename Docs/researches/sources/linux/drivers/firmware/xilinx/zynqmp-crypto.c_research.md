# Research: sources/linux/drivers/firmware/xilinx/zynqmp-crypto.c

## Purpose
This file exports Xilinx/AMD firmware-layer helpers for secure crypto operations. It wraps ZynqMP and Versal secure firmware APIs for AES, SHA, platform feature selection, and AES-GCM operation sequencing.

## Important APIs and Data Structures
- `zynqmp_pm_aes_engine()` invokes `PM_SECURE_AES` with an AES parameter-structure address and returns firmware payload word 1 through `out`.
- `zynqmp_pm_sha_hash()` invokes `PM_SECURE_SHA` with address, size, and SHA operation flags for init/update/final behavior.
- `xlnx_get_crypto_dev_data()` selects platform-specific crypto device data by comparing firmware family info against a caller-provided `struct xlnx_feature` table and checking firmware feature availability.
- Versal AES helpers wrap secure API IDs for key write/zero, operation init, AAD update, encrypt update/final, decrypt update/final, and AES block initialization.
- All public functions are exported with `EXPORT_SYMBOL_GPL`.

## Control Flow
Each crypto helper validates only the local pointer arguments it owns, splits 64-bit DMA/physical addresses into upper and lower 32-bit words, and delegates the actual operation to `zynqmp_pm_invoke_fn()`. `xlnx_get_crypto_dev_data()` first retrieves the platform family code, scans the feature table until a zero-family sentinel, calls `zynqmp_pm_feature()` for the matching feature ID, and returns either the feature data pointer or an `ERR_PTR()`.

## Dependencies
- Firmware call IDs, `PAYLOAD_ARG_CNT`, `struct xlnx_feature`, and invocation helpers from `<linux/firmware/xlnx-zynqmp.h>`.
- Address helpers `upper_32_bits()` and `lower_32_bits()`.
- Module/export infrastructure.

## Integration Points
- Crypto accelerator drivers call these exported helpers instead of invoking secure firmware APIs directly.
- Platform-specific crypto device selection is table-driven through `xlnx_get_crypto_dev_data()`.
- The file is built whenever `CONFIG_ZYNQMP_FIRMWARE` is enabled, so the symbols are available with the core firmware interface.

## Risks
- Most helpers trust callers to pass firmware-accessible addresses and correctly formatted request structures.
- Argument order differs between some APIs: ZynqMP AES sends upper then lower address, while several Versal helpers send lower then upper as required by their firmware API IDs.
- `zynqmp_pm_aes_engine()` writes `ret_payload[1]` to `out` regardless of the return status, so callers must treat `out` as meaningful only on success.
- Feature-table scanning relies on a terminating entry with `family == 0`.

## Test/Build Signals
- Build requires the core ZynqMP firmware API declarations.
- Symbol availability can be checked through module linkage for client crypto drivers.
- Runtime validation should cover AES/SHA firmware calls with known buffers, error propagation for unsupported features, and family-table fallback to `-ENODEV`.
