# Research: sources/linux/drivers/crypto/inside-secure/eip93/Makefile

## Purpose
This Makefile fragment defines the final EIP93 driver build artifact and the object files linked into it.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_EIP93) += crypto-hw-eip93.o` conditionally emits the EIP93 driver object/module.
- `crypto-hw-eip93-y += eip93-main.o eip93-common.o` lists the core implementation objects.
- `crypto-hw-eip93-y += eip93-cipher.o eip93-aead.o` adds cipher and AEAD support objects.
- `crypto-hw-eip93-y += eip93-hash.o` adds hash support.

## Control Flow
- Build control follows `CONFIG_CRYPTO_DEV_EIP93`. If enabled, Kbuild links the listed five objects into `crypto-hw-eip93.o`; otherwise none of them are emitted.

## Dependencies
- Depends directly on the existence of the listed EIP93 source files.
- Depends on `CRYPTO_DEV_EIP93` from the sibling Kconfig file.
- The object split mirrors the Kconfig help text: core, cipher, AEAD, and hash responsibilities are separate compilation units.

## Integration Points
- Integrates with the top-level `inside-secure/Makefile`, which always descends into `eip93/`.
- Connects the Kconfig symbol to the actual driver implementation layout.
- The object naming suggests a driver that spans multiple crypto API classes, matching the Kconfig algorithm claims.

## Risks
- If any algorithm support is removed or reorganized, this object list must be updated to avoid dead objects or unresolved references.
- The use of `-y` rather than a conditional per-object list means every listed object is included whenever the config symbol is enabled, even if some subfeatures become optional later.

## Test/Build Signals
- The primary build signal is successful linkage of `crypto-hw-eip93.o` when `CONFIG_CRYPTO_DEV_EIP93` is set.
- Missing or renamed source files would cause immediate build failures, making this fragment a direct check on implementation layout consistency.

