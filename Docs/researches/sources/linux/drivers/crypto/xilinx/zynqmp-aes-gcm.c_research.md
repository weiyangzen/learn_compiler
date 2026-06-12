# Research: sources/linux/drivers/crypto/xilinx/zynqmp-aes-gcm.c

## Purpose
Provides hardware-accelerated AES-GCM AEAD support for ZynqMP and Versal platforms, with separate handling for normal software-supplied keys and platform/secure key sources.

## Important APIs/data structures
- `struct xilinx_aead_dev`: shared device-wide state with crypto engine and selected algorithm table.
- `struct xilinx_aead_tfm_ctx`: per-transform key storage, DMA-mapped key buffer, authsize, key source, and fallback cipher.
- `zynqmp_aes_aead_cipher()` and `versal_aes_aead_cipher()`: firmware-facing hardware execution back ends.
- `zynqmp_fallback_check()` / `versal_fallback_check()`: enforce hardware constraints and decide when software fallback is required.
- Algorithm arrays `zynqmp_aes_algs[]`, `versal_aes_algs[]`, selected through `aes_feature_map[]`.

## Control flow
Module init registers a platform driver and creates a matching platform device. Probe asks firmware what AES feature family is present, sets the DMA mask, allocates a shared crypto engine, and registers the appropriate AEAD algorithms. Transform init allocates fallback AEAD state and a DMA-mapped key buffer for normal-key variants, while secure-key variants skip fallback allocation. Setkey paths either copy raw AES keys into the DMA buffer or parse `struct xilinx_hwkey_info` to select hardware key sources. Encrypt/decrypt entry points set the operation, check whether the request shape is hardware-compatible, and either queue to the engine or use software fallback. Engine workers call firmware PM APIs, copy data in/out of bounce buffers, and finalize the request.

## Dependencies
- Linux crypto engine and AEAD APIs.
- Xilinx PM firmware interfaces for ZynqMP and Versal AES operations.
- DMA mapping, scatterwalk, and platform-device infrastructure.

## Integration points
- Exposes `gcm(aes)` and `gcm(paes)` driver variants for both ZynqMP and Versal families.
- Selected at probe time through `xlnx_get_crypto_dev_data(aes_feature_map)`.
- Integrates with the kernel crypto API as asynchronous AEAD algorithms.

## Risks
- This file is allocation-heavy: request data and firmware parameter blocks are copied into temporary buffers on every operation.
- Hardware compatibility rules are strict and platform-specific; unsupported shapes either fall back or return `-EOPNOTSUPP` for secure-key modes.
- Global singleton `aead_dev` means only one instance is supported.
- Firmware return codes are collapsed to a small set of kernel errors, which limits observability.

## Test/build signals
- Runtime signal is successful probe plus `crypto_engine_register_aead()` for each selected algorithm.
- Functional signal is correct encryption/decryption and tag verification through firmware-backed paths, with fallback covering unsupported request shapes.
- No file-local tests exist.
