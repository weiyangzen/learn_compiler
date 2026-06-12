# Research: sources/linux/arch/s390/include/uapi/asm/pkey.h

## Purpose
Defines the userspace ABI for the s390 `pkey` device. The header describes how userspace requests secure-key generation, clear-to-secure conversion, protected-key extraction, key verification, and APQN discovery across CCA, EP11, ECC, and UV-secret backed key material.

## Important APIs/data structures
`enum pkey_key_type` and `enum pkey_key_size` are the central typed selectors for newer ioctls. `struct pkey_apqn` identifies AP adapter/domain pairs. `struct pkey_protkey`, `struct pkey_seckey`, `struct pkey_clrkey`, and `struct ep11kblob_header` define the payload forms. The ioctl request structs are grouped by workflow: generation (`pkey_genseck`, `pkey_genseck2`, `pkey_genprotk`), conversion (`pkey_clr2seck*`, `pkey_sec2protk`, `pkey_kblob2pkey*`), verification (`pkey_verifykey*`, `pkey_verifyprotk`), and APQN enumeration (`pkey_apqns4key`, `pkey_apqns4keytype`).

## Control flow
There is no executable code here; control flow is encoded in ioctl contracts. Legacy ioctls use fixed-size inline blobs. Newer ioctls increasingly move to user pointers plus in/out length fields so callers can probe required sizes, pass APQN lists, and retry with refined buffers.

## Dependencies
Depends on `linux/ioctl.h` and `linux/types.h`. Semantically it depends on the kernel `pkey` driver, AP bus crypto adapters, and CPACF/EP11/CCA key semantics that interpret the flags and blob formats.

## Integration points
Userspace talks to `/dev/pkey` with the `PKEY_*` ioctls. APQN discovery interfaces are the bridge to AP bus topology, while protected-key conversion feeds consumers that want CPACF-usable keys without retaining cleartext.

## Risks
Most structs contain user pointers and length pairs, so mismatched buffer sizing is the primary ABI hazard. The comments also make clear that APQN iteration may partially succeed across multiple adapters, and that some operations only support exact APQNs, not wildcard `0xFFFF` values.

## Test/build signals
This is UAPI: compatibility matters more than unit coverage. Build signal is successful inclusion by both libc-style userspace and kernel code. Runtime validation comes from successful ioctl round-trips against real s390 crypto hardware or emulated environments that expose the `pkey` driver.
