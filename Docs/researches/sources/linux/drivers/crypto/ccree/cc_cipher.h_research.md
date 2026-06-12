# Research: sources/linux/drivers/crypto/ccree/cc_cipher.h

## Purpose
This header defines per-request cipher DMA state, the protected-key token layout consumed by `cc_cipher_sethkey()`, and the public allocation hooks for the cipher subsystem.

## Important APIs/Data Structures
- `struct cipher_req_ctx`: per-request state with generic async context, selected DMA buffer type, in/out SG counts, duplicated IV pointer, and MLLI parameters.
- `struct cc_hkey_info`: packed token format describing a protected key by length and slot identifiers.
- `CC_HW_KEY_SIZE`: canonical token size used as the min/max key size for protected-key algorithms.
- `cc_cipher_alloc()` / `cc_cipher_free()`: exported lifecycle hooks.

## Control Flow
- `cc_cipher.c` uses `struct cipher_req_ctx` as the request memory layout sized in `cc_cipher_init()`.
- Protected-key algorithms expose `CC_HW_KEY_SIZE` as both min and max key size; `cc_cipher_sethkey()` then unpacks the token defined here.
- Buffer-manager code reads the MLLI and DMA-type fields in `struct cipher_req_ctx` during map/unmap operations.

## Dependencies
- Includes `cc_driver.h` and `cc_buffer_mgr.h` because request contexts depend on `struct async_gen_req_ctx`, DMA-type enums, and MLLI parameter types.

## Integration Points
- This header is shared directly between cipher execution code and the DMA preparation layer.
- The packed token format is part of the kernel-visible API for protected-key algorithms such as `xts(paes)` and `cbc(psm4)`.

## Risks
- `struct cc_hkey_info` is packed and externally interpreted; field-order or size changes would break protected-key userspace/kernel callers.
- Request-context layout changes must remain synchronized with `crypto_skcipher_set_reqsize()` calculations and buffer-manager expectations.

## Test/Build Signals
- Build signal: protected-key algorithms in `cc_cipher.c` reference `CC_HW_KEY_SIZE` directly, so header/implementation mismatch would fail quickly.
- Runtime signal: the token layout is validated at setkey time, providing an immediate sanity check for callers.

