# Research: sources/linux/drivers/ufs/core/ufshcd-crypto.h

## Purpose
This header provides inline helpers for attaching blk-crypto request state to UFS command descriptors and declares the UFS crypto lifecycle APIs, with no-op fallbacks when UFS crypto is disabled.

## Important APIs/Data Structures
- Request helpers: `ufshcd_prepare_lrbp_crypto()`, `ufshcd_prepare_req_desc_hdr_crypto()`, `ufshcd_crypto_fill_prdt()`, and `ufshcd_crypto_clear_prdt()`.
- Lifecycle APIs: `ufshcd_crypto_enable()`, `ufshcd_hba_init_crypto_capabilities()`, `ufshcd_init_crypto()`, and `ufshcd_crypto_register()`.
- Uses `struct request`, `struct ufshcd_lrb`, `struct request_desc_header`, `struct scsi_cmnd`, `struct ufs_hba`, and blk-crypto request context fields.

## Control Flow
- Enabled helpers copy keyslot index and DUN from the request into the local reference block, set crypto header bits in the request descriptor, optionally let variant ops fill crypto PRDT data, and zero PRDT entries when keys may be embedded there.
- Disabled helpers compile to no-ops or safe success/false returns.

## Dependencies
Depends on SCSI command types, UFS HBA/HCI definitions, blk-crypto request context, and optional variant operation `fill_crypto_prdt`.

## Integration Points
Included by UFS command submission code to prepare encrypted requests before doorbell submission and to clean sensitive PRDT data afterward. It complements `ufshcd-crypto.c`.

## Risks
Incorrect DUN or keyslot propagation corrupts encrypted data. PRDT zeroization is required for `UFSHCD_QUIRK_KEYS_IN_PRDT` to avoid key leakage. Disabled stubs must preserve non-crypto I/O behavior.

## Test/Build Signals
Compile with `CONFIG_SCSI_UFS_CRYPTO` enabled and disabled. Runtime signals include crypto descriptor bits set only for encrypted requests and PRDT zeroization on quirked hardware after command completion.
