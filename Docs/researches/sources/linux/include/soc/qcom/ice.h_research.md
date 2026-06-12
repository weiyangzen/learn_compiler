# Research: sources/linux/include/soc/qcom/ice.h

## Purpose
This header declares the public interface for Qualcomm Inline Crypto Engine support. It allows storage or bus clients to enable ICE, manage runtime power state, program or evict crypto keys, and use hardware-wrapped key operations.

## Important APIs/Data Structures
`struct qcom_ice` is opaque. APIs include `qcom_ice_enable()`, `qcom_ice_resume()`, `qcom_ice_suspend()`, `qcom_ice_program_key()`, `qcom_ice_evict_key()`, `qcom_ice_get_supported_key_type()`, `qcom_ice_derive_sw_secret()`, `qcom_ice_generate_key()`, `qcom_ice_prepare_key()`, `qcom_ice_import_key()`, and `devm_of_qcom_ice_get()`. Key buffers use sizes from the blk-crypto API.

## Control Flow
A client obtains an ICE handle with `devm_of_qcom_ice_get()`, enables/resumes the engine, queries supported key type if needed, programs keys into slots, evicts keys when done, and suspends/resumes around power-management transitions. Hardware-wrapped key workflows generate, import, prepare, and derive secrets through separate APIs.

## Dependencies
It includes `<linux/blk-crypto.h>` for crypto key types and constants and `<linux/types.h>` for integer types. `struct device` is referenced by prototype and must be visible to consumers through kernel include chains.

## Integration Points
It integrates with block-layer inline encryption, UFS/eMMC storage controllers, device tree lookup, and platform power management. The opaque handle keeps implementation details out of clients.

## Risks
Key slot management and power state ordering are critical. Programming a key while suspended or evicting the wrong slot can break storage encryption. Buffer sizes must match blk-crypto constants, especially for hardware-wrapped keys.

## Test/Build Signals
Build signals include storage drivers compiling against the API. Runtime signals include successful ICE lookup, enable/resume/suspend cycles, key programming/eviction, supported key type reporting, and encrypted I/O passing blk-crypto tests.
