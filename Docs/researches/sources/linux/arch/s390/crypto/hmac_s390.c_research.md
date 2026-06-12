# Research: sources/linux/arch/s390/crypto/hmac_s390.c

## Purpose
This file implements CPACF-accelerated HMAC for SHA-224, SHA-256, SHA-384, and SHA-512 on s390. It exposes the algorithms as shash implementations that use KMAC for the main HMAC operation and KLMD or KIMD helpers for long-key hashing and state import or export support.

## Important APIs/Data Structures
Important data structures are s390_hmac_ctx for the normalized key, union s390_kmac_gr0 for the KMAC control word, and s390_kmac_sha2_ctx for the parameter block, control register state, and buffered length tracking. The algorithm registration table s390_hmac_algs[] describes four shash_alg instances produced by the S390_HMAC_SHA2_ALG macro. Important entry points are s390_hmac_sha2_setkey, init, update, finup, digest, export, import, hmac_s390_init, and hmac_s390_exit.

## Control Flow
setkey normalizes keys, hashing oversized keys down to digest size when required. init copies the prepared key into the KMAC parameter block and selects the right CPACF function code; update processes full blocks and tracks message length, while finup or digest finalize the operation by programming the message-bit-length field and copying the resulting chaining value to the output buffer. Module initialization probes for the required KLMD and KMAC functions and registers only the algorithms whose function codes exist on the current CPU.

## Dependencies
It depends on the kernel crypto shash framework, SHA-2 constants, HMAC definitions, CPACF KMAC or KLMD or KIMD instructions, module infrastructure, and the cpu feature gate provided by module_cpu_feature_match.

## Integration Points
The Makefile builds it under CONFIG_CRYPTO_HMAC_S390, and consumers access it through standard crypto names like hmac(sha256). Export and import support also make it usable by generic shash state save or restore paths.

## Risks
The parameter-block layout is size-sensitive and differs between SHA-256-family and SHA-512-family functions, so any digest-size or block-size mistake will corrupt results subtly. State export or import is another delicate area because the code reconstructs intermediate HMAC state rather than storing a purely opaque hardware blob.

## Test/Build Signals
The init path logs registration decisions and fails early if required CPACF functions are absent. Functional validation comes from correct crypto registration and from known-answer or generic HMAC self-tests exercised through the kernel crypto API.
