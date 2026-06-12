# Research: sources/linux/include/uapi/linux/blk-crypto.h

## Purpose
`blk-crypto.h` defines block-device ioctl ABI for managing wrapped encryption keys. It exposes request structures for importing raw keys, generating long-term wrapped keys, and preparing ephemeral wrapped keys, plus the ioctl command numbers allocated in the block-device ioctl space.

## Important APIs/data structures
- `struct blk_crypto_import_key_arg`:
  - `raw_key_ptr` and `raw_key_size` point to the raw input key.
  - `lt_key_ptr` and `lt_key_size` point to the output long-term wrapped key buffer.
  - `reserved[4]` preserves extension space and must be zeroed by callers.
- `struct blk_crypto_generate_key_arg`:
  - `lt_key_ptr` and `lt_key_size` receive a generated long-term wrapped key.
  - `reserved[4]` preserves extension space.
- `struct blk_crypto_prepare_key_arg`:
  - `lt_key_ptr` and `lt_key_size` identify an input long-term wrapped key.
  - `eph_key_ptr` and `eph_key_size` identify an output ephemeral wrapped key buffer.
  - `reserved[4]` preserves extension space.
- Ioctls:
  - `BLKCRYPTOIMPORTKEY` uses `_IOWR(0x12, 137, struct blk_crypto_import_key_arg)`.
  - `BLKCRYPTOGENERATEKEY` uses `_IOWR(0x12, 138, struct blk_crypto_generate_key_arg)`.
  - `BLKCRYPTOPREPAREKEY` uses `_IOWR(0x12, 139, struct blk_crypto_prepare_key_arg)`.

## Control flow
The header defines ioctl payloads for three key-management flows:
- Import flow: user space supplies a raw key buffer and an output buffer for a long-term wrapped key; the block layer or driver writes the wrapped key back.
- Generate flow: user space supplies an output buffer and asks the device/kernel path to generate a long-term wrapped key.
- Prepare flow: user space supplies a long-term wrapped key and an output buffer for a short-lived ephemeral wrapped key.
- All pointer fields are represented as `__u64` rather than C pointers so the ioctl ABI is stable across 32-bit and 64-bit user-space processes.

## Dependencies
- Includes `linux/ioctl.h` for `_IOWR`.
- Includes `linux/types.h` for `__u64`.
- Shares ioctl type code `0x12` with other block-device ioctls.

## Integration points
- Integrates with block-device file descriptor ioctl handling.
- Works alongside other block ioctls in the same number space; the comment reserves 140 and 141 for possible future blk-crypto expansion and notes that further expansion needs more allocation.
- Integrates with hardware or kernel facilities that can wrap raw, long-term, and ephemeral keys.
- User-space storage setup tools can use these structures to avoid embedding native pointers in ABI payloads.

## Risks
- Pointer fields are numeric user addresses. Kernel handlers must validate, copy, and bounds-check all buffers and sizes.
- Reserved fields should be checked for zero to preserve forward compatibility.
- Key material is security-sensitive; partial copies, error paths, logs, or uninitialized output buffers could leak secrets.
- Ioctl number space is scarce. Adding commands beyond the reserved slots risks collision with unrelated block ioctls.
- Size fields are 64-bit; handlers must guard against overflow when allocating or copying.

## Test/build signals
- Header compile tests should verify ioctl macros expand with the expected structure sizes.
- ABI tests should check structure sizes and field offsets on 32-bit and 64-bit builds.
- Negative ioctl tests should cover invalid pointers, zero or oversized buffers, nonzero reserved fields, and insufficient output size.
- Security tests should verify key buffers are not leaked through padding or failed-output paths.
