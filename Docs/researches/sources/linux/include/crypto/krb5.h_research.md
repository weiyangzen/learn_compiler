# Research: sources/linux/include/crypto/krb5.h

## Purpose
This header defines Kerberos crypto enctype/checksum constants and helper APIs for encryption, checksum, MIC verification, and PRF+ derivation.

## Important APIs and Data Structures
It defines Kerberos enctype constants, checksum type constants, key-usage seeds, and `enum krb5_crypto_mode`. `struct krb5_buffer` describes buffer slices. `struct krb5_enctype` records enctype metadata, crypto algorithm names, key sizes, confounder/checksum lengths, and function hooks for key derivation/encryption/checksum handling.

## Control Flow
Callers select a `krb5_enctype`, prepare encryption or checksum transforms, validate lengths, locate encrypted/checksummed data, then decrypt, verify MICs, or compute PRF+ output. Mode-specific hooks encode Kerberos protocol differences in encryption and checksum formatting.

## Dependencies
The header depends on Linux crypto core, AEAD, hash APIs, and scatterlists.

## Integration Points
Kernel Kerberos consumers, notably network authentication code, use this API to map protocol enctypes to kernel crypto algorithms and message layouts.

## Risks
Kerberos key usage, confounder lengths, checksum truncation, and enctype-specific layout are interoperability-sensitive. Unsupported legacy enctypes must fail clearly, and buffer ranges must be validated before scatterlist processing.

## Test and Build Signals
Signals include Kerberos test vectors for AES/CTS/HMAC variants, MIC verification failure tests, PRF+ vectors, unsupported enctype errors, and builds with required crypto algorithms enabled.
