# Research: sources/linux/include/linux/asn1.h

## Purpose
This header defines ASN.1 BER/DER/CER class, method, tag, and indefinite-length constants used by kernel ASN.1 encoders and decoders.

## Important APIs and Data Structures
`enum asn1_class` defines universal, application, context, and private classes with `ASN1_CLASS_BITS` as the encoded mask. `enum asn1_method` defines primitive and constructed methods with `ASN1_CONS_BIT`. `enum asn1_tag` enumerates common universal tags including integer, bit string, octet string, null, OID, sequence, set, time/string forms, and long-form tag marker. `ASN1_INDEFINITE_LENGTH` names the BER indefinite length byte.

## Control Flow
There is no executable flow. The values are used when constructing or interpreting ASN.1 tag bytes and length forms.

## Dependencies
The header has no includes and exports protocol constants only.

## Integration Points
ASN.1 parser bytecode, DER/BER decoder implementations, ASN.1 encoders, key/certificate parsers, and crypto/authentication code use these symbolic constants.

## Risks
The constants define protocol encodings, so changing them would break wire-format compatibility. Users must distinguish class, constructed bit, and tag bits correctly, especially for long-form tags and indefinite lengths.

## Test and Build Signals
Build signals include ASN.1 decoder and encoder users compiling. Runtime signals include successful parsing/encoding of certificates, keys, signatures, and other ASN.1-backed payloads.
