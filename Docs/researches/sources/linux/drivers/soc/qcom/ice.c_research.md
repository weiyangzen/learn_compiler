# Research: sources/linux/drivers/soc/qcom/ice.c

## Purpose
This driver provides Qualcomm Inline Crypto Engine support to storage consumers, including ICE hardware enable/resume/suspend, keyslot programming, and optional Hardware Key Manager wrapped-key operations.

## Important APIs/Data Structures
`struct qcom_ice` stores the device, MMIO base, core clock, HWKM usage state, initialization flag, and HWKM version. Exported APIs include `qcom_ice_enable()`, `qcom_ice_resume()`, `qcom_ice_suspend()`, `qcom_ice_program_key()`, `qcom_ice_evict_key()`, `qcom_ice_get_supported_key_type()`, wrapped-key helpers (`derive_sw_secret`, `generate_key`, `prepare_key`, `import_key`), and `devm_of_qcom_ice_get()`. `union crypto_cfg` encodes ICE crypto configuration registers.

## Control Flow
`qcom_ice_probe()` maps standalone ICE registers and calls `qcom_ice_create()`. Consumers can alternatively call `devm_of_qcom_ice_get()`, which supports legacy consumer-owned `ice` resources or a `qcom,ice` phandle to a standalone ICE device. Creation verifies SCM availability, enables clocks, checks ICE version/fuses, decides whether HWKM wrapped keys are usable based on SCM support and the `use_wrapped_keys` module parameter, and returns the engine. Enable/resume programs low-power and optimization sequences, initializes HWKM if selected, and waits for BIST completion.

## Dependencies
The driver depends on platform MMIO, clocks, OF/phandles, device links, Qualcomm SCM firmware calls, blk-crypto key types, and optional HWKM support in TrustZone. Kconfig selects `QCOM_SCM`.

## Integration Points
ICE-capable storage drivers acquire an engine through `devm_of_qcom_ice_get()`, advertise the key type from `qcom_ice_get_supported_key_type()`, and call program/evict helpers for keyslots. Raw keys are programmed through SCM with endian conversion; wrapped keys require HWKM mode and TrustZone key management calls.

## Risks
Raw-key and wrapped-key modes are mutually exclusive and chosen early; changing the module parameter affects advertised storage crypto capabilities. Unsupported ICE versions, blown fuses, missing SCM, or absent clock resources prevent use. Wrapped-key programming requires HWKM initialization and slot translation differences between HWKM v1 and v2. Key material handling must preserve `memzero_explicit()` for raw-key temporary buffers.

## Test/Build Signals
Build with `CONFIG_QCOM_INLINE_CRYPTO_ENGINE=y/m`. Runtime validation should cover standalone and legacy DT acquisition, clock enable/resume/suspend, unsupported fuse/version handling, raw AES-256-XTS key programming, wrapped-key mode with SCM support, key eviction, and storage stack encryption tests.
