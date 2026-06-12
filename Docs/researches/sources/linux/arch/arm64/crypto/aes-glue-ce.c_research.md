# Research: sources/linux/arch/arm64/crypto/aes-glue-ce.c

## Purpose
This file instantiates the generic AES skcipher glue for the ARMv8 Crypto Extensions backend.

## Important APIs/data structures
Its entire API surface is the preprocessor contract: it defines `USE_V8_CRYPTO_EXTENSIONS` and includes `aes-glue.c`. That causes the shared implementation to bind to `ce_aes_*` routines, use mode label `"ce"`, assign higher algorithm priority, and register the Crypto Extensions-backed algorithm names.

## Control flow
There is no standalone control flow here. At compile time the macro changes conditional sections inside `aes-glue.c`, and at runtime the resulting module uses `module_cpu_feature_match(AES, aes_init)`.

## Dependencies
It depends completely on `aes-glue.c` being written as a parametric include file and on the `ce_aes_*` symbols being provided elsewhere in the arm64 crypto code.

## Integration points
The file is linked into `aes-ce-blk.o` by the arm64 crypto Makefile and becomes the Crypto Extensions implementation of ECB, CBC, CTR, XCTR, XTS, CTS-CBC, and ESSIV-CBC AES.

## Risks
The include-based pattern is compact but non-obvious. Any change in `aes-glue.c` that assumes a direct compilation unit rather than macro specialization can break this file silently.

## Test/build signals
Successful compilation and registration of `*-aes-ce` skcipher algorithms on AES-capable CPUs is the main signal.
