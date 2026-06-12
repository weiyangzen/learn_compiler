# Research: sources/linux/scripts/sign-file.c

## Purpose
`sign-file.c` signs a kernel module with a PKCS#7/CMS signature or appends an externally supplied raw signature, then writes the kernel module signature trailer.

## Important APIs/Data Structures
Important functions are `format()`, `pem_pw_cb()`, `read_private_key_pkcs11()`, `read_private_key()`, `read_x509()`, and `main()`. It uses OpenSSL `EVP_PKEY`, `X509`, `CMS_ContentInfo`, `BIO`, `module_signature`, `MODULE_SIGNATURE_MARKER`, and helpers from `ssl-common.h`.

## Control Flow
`main()` parses `-s`, `-d`, `-p`, and `-k`, opens the module, reads private key and X.509 certificate unless raw signature mode is selected, creates/finalizes a detached CMS signature, optionally saves `.p7s`, copies module data to the destination, appends signature bytes, appends `struct module_signature` with network-order signature length, appends the marker, and renames into place when signing in place.

## Dependencies
It depends on OpenSSL, optional OpenSSL 3 providers or legacy PKCS#11 engine support, `KBUILD_SIGN_PIN`, Linux `module_signature.h`, and standard C/POSIX APIs.

## Integration Points
Kbuild uses this utility when module signing is enabled. The kernel module loader later consumes the trailer and marker.

## Risks
OpenSSL version differences affect PKCS#11 and ML-DSA behavior. Password callbacks intentionally try a passphrase once. Raw signature mode trusts the caller to provide compatible signature data. Destination handling must avoid clobber mistakes.

## Test/Build Signals
Success produces a signed module or `.p7s` in sign-only mode. Failures are fatal through `ERR()` with drained OpenSSL diagnostics. Module loader acceptance is the end-to-end validation.
