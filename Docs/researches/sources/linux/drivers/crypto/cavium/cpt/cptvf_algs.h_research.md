# Research: sources/linux/drivers/crypto/cavium/cpt/cptvf_algs.h

## Purpose
- Defines the software request/context formats used by the CPT VF skcipher implementation.

## Important APIs/Data Structures
- Enumerates request/core types and cipher identifiers through `enum req_type`, `enum cipher_type`, and `enum aes_type`.
- `union encr_ctrl` models the hardware crypto control word fields.
- `struct enc_context`, `struct fchmac_context`, and `struct fc_context` define the payload copied into device-visible request buffers.
- `struct cvm_enc_ctx`, `struct cvm_des3_ctx`, and `struct cvm_req_ctx` hold per-transform keying state and per-request working state.
- Declares `cptvf_do_request()` as the VF’s request submission entry point.

## Control Flow
- Header-only: the request and key context structs are filled by `cptvf_algs.c` and then consumed by `cptvf_reqmanager.c`.

## Dependencies
- Includes `request_manager.h` for the generic CPT request description.

## Integration Points
- This file is the bridge between Linux crypto transforms and the generic CPT request manager.
- The control-word layout must stay aligned with the microcode expectation used by the SE core path.

## Risks
- The key buffers and control layout are hardware-specific and packed implicitly through struct layout and endian conversion done by the caller.
- `MAX_DEVICES`, `MAX_KEY_SIZE`, and fixed offsets such as `KEY2_OFFSET` encode policy that the implementation relies on without additional validation.

## Test/Build Signals
- Build signal: skcipher code depends on these enums and structs to match request-building logic.
- Runtime signal: correct encrypt/decrypt behavior depends on these context layouts matching the firmware contract.
