# Research: sources/linux/tools/certs/print-cert-tbs-hash.sh

## Purpose
`print-cert-tbs-hash.sh` computes the hash of an X.509 certificate's TBSCertificate section. The result is intended as the description for keys loaded into the Linux blacklist keyring.

## Important APIs/Data Structures
The script uses `openssl x509`, `openssl asn1parse`, and `openssl dgst`. It extracts the TBS byte offset, length, and certificate signature digest algorithm with a regular expression over ASN.1 parse output.

## Control Flow
The script validates that a certificate path was provided, normalizes PEM/DER input through `openssl x509`, parses ASN.1 to find the second SEQUENCE containing TBSCertificate, maps the certificate signature algorithm to a digest command, and prints the digest of the exact TBS byte range without a trailing newline.

## Dependencies
It depends on Bash, OpenSSL CLI behavior, certificate parsing rules, and Linux key blacklist conventions described in the script comments.

## Integration Points
The output is designed to be redirected into a hash file, signed into PKCS#7, and loaded with `keyctl padd blacklist` on managed systems.

## Risks
ASN.1 parse formatting changes or unexpected certificate structures could break the regex. Only digest algorithms recognized by the script can be used. The output intentionally omits a newline, which is easy to disturb if wrapping or modifying the script.

## Test/Build Signals
No build step is required. Runtime validation is running the script on known PEM and DER certificates and comparing the produced TBS hash against an independent OpenSSL extraction.
