# Research: sources/linux/drivers/crypto/intel/qat/qat_common/icp_qat_hw.h

## Purpose
Provides shared hardware-facing enums, capability masks, cipher/auth configuration builders, and descriptor block layouts for QAT crypto services.

## Important APIs/data structures
Major definitions include `enum icp_qat_hw_auth_algo`, `enum icp_qat_hw_auth_mode`, `enum icp_qat_hw_cipher_algo`, `enum icp_qat_hw_cipher_mode`, `enum icp_qat_slice_mask`, and `enum icp_qat_capabilities_mask`. Important structs are `struct icp_qat_hw_auth_config`, `struct icp_qat_hw_ucs_cipher_config`, `struct icp_qat_hw_auth_counter`, `struct icp_qat_hw_auth_setup`, `struct icp_qat_hw_auth_algo_blk`, and the cipher config structures later in the file. Key builders include `ICP_QAT_HW_AUTH_CONFIG_BUILD()` and the cipher config macros used by `qat_algs.c`.

## Control flow
This header does not execute, but it drives session-construction control flow. Upper-layer code selects cipher/auth enums, builds hardware configuration words, sizes HMAC state regions, and populates content descriptors that firmware later consumes.

## Dependencies
Depends on Linux bit helpers and standard integer types only.

## Integration points
Used heavily by `qat_algs.c` and by service-specific protocol headers. Capability bits here also gate feature selection such as AES V2 behavior in symmetric crypto paths.

## Risks
This file encodes a large amount of hardware contract surface. Wrong enum selection or mismatched state-size constants can misplace descriptor fields and cause silent crypto failures. Capability bits are also used as feature switches, so stale masks can produce invalid fast-path choices.

## Test/build signals
Build-time use across symmetric crypto code is the first signal. Runtime validation comes from correct AEAD/skcipher behavior, working AES V2 special cases, and no descriptor-format related firmware errors.
