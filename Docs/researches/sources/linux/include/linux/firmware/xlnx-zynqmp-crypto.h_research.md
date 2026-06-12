# Research: sources/linux/include/linux/firmware/xlnx-zynqmp-crypto.h

## Purpose
This header declares firmware-mediated cryptographic APIs for AMD/Xilinx ZynqMP and Versal secure services. It covers legacy ZynqMP AES/SHA calls and Versal AES operation steps exposed through the firmware layer.

## Important APIs/Data Structures
- `struct xlnx_feature` identifies platform family, feature id, and feature-specific data.
- `XSECURE_API_AES_*` constants encode xilSecure AES command ids.
- ZynqMP APIs include `zynqmp_pm_aes_engine()` and `zynqmp_pm_sha_hash()`.
- Feature discovery uses `xlnx_get_crypto_dev_data()`.
- Versal AES calls include key write/zero, operation init, AAD update, encrypt/decrypt update, encrypt/decrypt final, and AES init.

## Control Flow
Drivers prepare request structures or buffers at firmware-visible addresses, then invoke the relevant PM firmware cryptographic call. Versal AES GCM-style use follows a staged flow: initialize the AES service, write or select keys, initialize an operation, feed AAD, perform encrypt/decrypt updates, and finalize.

## Dependencies
The file relies on core integer types and error pointer conventions from headers included before or by users. API bodies are available only when `CONFIG_ZYNQMP_FIRMWARE` is reachable.

## Integration Points
It is included by `xlnx-zynqmp.h` and consumed by crypto/security drivers that delegate key handling or cryptographic transforms to platform firmware.

## Risks
Firmware-visible address arguments are raw `u64` values; incorrect DMA mapping or buffer layout will cause firmware failures. Key source, key length, and command sequencing must match firmware expectations. Disabled firmware support returns `-ENODEV` for integer APIs and `ERR_PTR(-ENODEV)` for feature data.

## Test/Build Signals
Build should cover reachable and unreachable firmware configurations. Runtime signals include firmware return codes, correct feature data lookup, successful AES stage sequencing, expected SHA hash status, and no use of error pointers as valid feature data.
