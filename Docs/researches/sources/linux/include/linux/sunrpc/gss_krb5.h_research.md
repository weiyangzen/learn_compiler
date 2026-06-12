# Research: sources/linux/include/linux/sunrpc/gss_krb5.h

## Purpose
Collects Kerberos 5 GSS token, checksum, encryption type, key usage, and mechanism error constants for the SUNRPC krb5 mechanism.

## Important APIs/data structures
Defines max key/checksum/block sizes, token IDs (`KG_TOK_*`, `KG2_TOK_*`), token flags, legacy signing/sealing enums, checksum types, Kerberos mechanism error codes, encryption type constants, and key usage constants.

## Control flow
No executable flow is defined here. The krb5 mechanism uses these constants while deriving keys, parsing tokens, selecting crypto algorithms, and mapping wire enctype/checksum IDs to kernel crypto routines.

## Dependencies
Depends on crypto skcipher declarations, RPCSEC_GSS client structs, and GSS error constants.

## Integration points
Used by SUNRPC Kerberos GSS implementation for krb5, krb5i, and krb5p authentication, integrity, and privacy services.

## Risks
Values are protocol-assigned; incorrect constants break interoperability with KDCs and peers. Deprecated or unsupported enctypes must be handled explicitly by implementation code.

## Test/build signals
Kerberos NFS mount tests across AES/ARCFOUR/Camellia where supported, MIC/wrap token verification, crypto algorithm availability, and interop with user-space GSS daemons are key signals.
