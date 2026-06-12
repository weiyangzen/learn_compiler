# Research: sources/linux/drivers/s390/crypto/zcrypt_ccamisc.h

## Purpose
This header defines the public CCA helper interface for zcrypt and pkey consumers. It describes CCA token formats, master-key selection constants, CCA information records, and function prototypes for token validation, key generation/import, protected-key derivation, facility queries, APQN selection, and helper lifecycle.

## Important APIs/Data Structures
Important token structures are `keytoken_header`, `secaeskeytoken`, `cipherkeytoken`, and `eccprivkeytoken`. Constants identify CCA and non-CCA token types and versions, including `TOKTYPE_CCA_INTERNAL`, `TOKTYPE_CCA_INTERNAL_PKA`, `TOKVER_CCA_AES`, and `TOKVER_CCA_VLSC`. `MAXCCAVLSCTOKENSIZE` bounds variable-length symmetric cipher tokens. Export flag bits such as `KMF1_XPRT_CPAC` describe cipher-key export capabilities. `struct cca_info` carries hardware type, AES/APKA/asymmetric master-key states, MKVPs, and serial number. `AES_MK_SET` and `APKA_MK_SET` select which master-key set `cca_findcard2()` filters against.

## Control Flow
The header itself has no executable flow. It establishes the contracts that `zcrypt_ccamisc.c` implements and that callers must respect: callers pass card/domain selectors, key buffers, optional output lengths/types, and `xflags`; implementation functions return zero or negative errno and update output buffers in place.

## Dependencies
It includes `asm/zcrypt.h`, `asm/pkey.h`, and `zcrypt_api.h`, so the declarations depend on kernel zcrypt ioctl structures, pkey key-size/type constants, AP queue abstractions, and `debug_info_t` from the included API path.

## Integration Points
This header is included by CCA helper implementation and by code that needs CCA token validation or CCA APQN discovery. It also exposes `zcrypt_ccamisc_init()` and `zcrypt_ccamisc_exit()` for module-level setup of memory pools and device status storage.

## Risks
The packed structures are direct views over binary key tokens. Any mismatch in field order, size, or endian expectations can make validation too permissive or reject valid tokens. Callers must supply buffers large enough for returned key tokens and protected keys; the API uses caller-owned length pointers for several outputs.

## Test/Build Signals
Successful compilation checks that the CCA constants and structure names align with `asm/pkey.h` and zcrypt API definitions. Runtime tests should pair this header with the C implementation and verify AES data keys, AES cipher keys, ECC private tokens, and APQN filtering.
