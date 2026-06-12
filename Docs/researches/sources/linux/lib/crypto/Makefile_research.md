# Research: sources/linux/lib/crypto/Makefile

## Purpose
This Makefile maps crypto library Kconfig symbols to object files, architecture-specific implementations, generated perlasm outputs, sanitizer exceptions, and clean targets. It is the build integration hub for `lib/crypto`.

## Important APIs/data structures
The file defines `obj-*` entries for library modules, per-library object lists such as `libaes-y`, `libchacha-y`, `libcurve25519-y`, and `libpoly1305-y`, and build commands such as `quiet_cmd_perlasm`, `cmd_perlasm`, and per-architecture perlasm flavors. It also sets targeted flags such as `CFLAGS_aes.o += -I$(src)/$(SRCARCH)`, `AFLAGS_arm/poly1305-core.o`, `GCOV_PROFILE_curve25519.o := n`, and `KASAN_SANITIZE_curve25519-hacl64.o := n`.

## Control flow
The build flow is declarative and conditional. Generic objects are added under their library symbols, then architecture-specific objects are appended under `_ARCH` symbols and architecture checks. Perlasm rules generate assembly for PowerPC, Poly1305, SHA-2, and x86 Poly1305 where needed, and `clean-files` lists generated outputs unconditionally.

## Dependencies
The file depends on Kconfig symbols, kernel build variables such as `SRCARCH`, `obj`, `src`, `PERL`, `FORCE`, and helper functions like `if_changed`. It also depends on per-architecture source files and perlasm scripts.

## Integration points
It connects `Kconfig` choices to the C and assembly files in this work item, including AES, AES-CFB, AES-GCM, ARC4, ARM AES, BLAKE2, ChaCha, Curve25519, GHASH, NH, Poly1305, and SHA1 objects.

## Risks
Missing `clean-files` entries leave generated assembly behind. Incorrect conditional object lists can link both incompatible back ends or omit required fallback code. Perlasm flavor changes require `if_changed` where output depends on flavor.

## Test/build signals
Useful signals are successful `lib/crypto` builds for each architecture branch, generated assembly freshness, and module linkage for every `obj-$(CONFIG_...)` library. Cross-architecture CI is especially important.
