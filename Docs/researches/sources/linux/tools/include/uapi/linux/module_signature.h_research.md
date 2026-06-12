# Research: sources/linux/tools/include/uapi/linux/module_signature.h

## Purpose

`module_signature.h` defines the appended Linux kernel module signature marker and metadata trailer layout used to identify and parse signed modules.

## Important APIs and Data Structures

`MODULE_SIGNATURE_MARKER` is the sentinel string appended before signature metadata. `enum module_signature_type` currently defines `PKEY_ID_PGP` and `PKEY_ID_X509`. `struct module_signature` stores algorithm, hash, id type, signer name length, key ID length, padding, and big-endian signature length.

## Control Flow

Module loading or tooling scans for the marker near the end of a module, reads the fixed trailer, then uses lengths to locate signer, key ID, and signature data. The kernel can then verify the signature according to algorithm and key identifier type.

## Dependencies

The header includes `<linux/types.h>` for fixed-width fields and big-endian integer annotations.

## Integration Points

It integrates module build/signing tools, kernel module loader verification, and public-key infrastructure for X.509 or legacy PGP-style identifiers.

## Risks

The signature length is big-endian, so host-endian parsing is wrong. Length fields are compact and must be bounds-checked against the module tail. Algorithm and hash IDs are numeric contracts with the verification stack.

## Test and Build Signals

Signals include signed module parsing, marker detection, correct big-endian signature length decoding, verification success for known-good signatures, and rejection of malformed length or marker data.
