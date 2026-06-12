# Research: sources/linux/include/uapi/linux/cryptouser.h

## Purpose
This header defines the netlink configuration/reporting ABI for Linux Crypto API algorithms.

## Important APIs/Data Structures
Message types include new, delete, update, get algorithm, delete RNG, and the deprecated get-stat command. `struct crypto_user_alg` identifies algorithm, driver, module, type, mask, refcount, and flags. Report structs describe larval, hash, cipher, block cipher, AEAD, compression, RNG, akcipher, KPP, acomp, and signature algorithms. Deprecated stat structs remain for ABI compatibility.

## Control Flow
Userspace sends crypto netlink requests such as `CRYPTO_MSG_GETALG`; the kernel replies with a `crypto_user_alg` and one of the typed report attributes selected by `enum crypto_attr_type_t`. Some commands and stat attributes are retained but marked unsupported.

## Dependencies
The header depends on Linux fixed-width types and generic netlink-style attribute framing outside this file.

## Integration Points
It integrates crypto API introspection/configuration tools, algorithm registration visibility, and kernel crypto subsystem netlink handlers.

## Risks
Deprecated stats must remain present but should not be used. Attribute enum placement is ABI-sensitive. `CRYPTO_REPORT_MAXSIZE` is based on the largest report currently modeled, so additions must consider buffer sizing.

## Test/Build Signals
Build signals are crypto userspace tools compiling against the message and report types. Runtime signals include correct algorithm dump output, per-type report attributes, and expected rejection or absence for deprecated statistics.
