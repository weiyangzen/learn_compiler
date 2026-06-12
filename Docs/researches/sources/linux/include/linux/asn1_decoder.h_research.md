# Research: sources/linux/include/linux/asn1_decoder.h

## Purpose
This header declares the kernel ASN.1 BER decoder entry point.

## Important APIs and Data Structures
It forward-declares `struct asn1_decoder` and declares `asn1_ber_decoder(const struct asn1_decoder *decoder, void *context, const unsigned char *data, size_t datalen)`.

## Control Flow
Callers pass a generated decoder table, caller context, input buffer, and input length. The implementation walks bytecode from `struct asn1_decoder`, matches ASN.1 fields, and invokes action callbacks using the supplied context.

## Dependencies
It includes `linux/asn1.h` and `linux/types.h`. It depends on bytecode definitions from `asn1_ber_bytecode.h` indirectly through the decoder structure definition used by callers.

## Integration Points
The function is used by kernel components that parse ASN.1-encoded material such as keys, certificates, signatures, and protocol blobs.

## Risks
ASN.1 parsing is commonly security-sensitive. Callers must pass accurate buffer lengths and action callbacks must validate semantic constraints beyond tag/length shape. A null or mismatched decoder table can make valid data fail or malformed data appear acceptable.

## Test and Build Signals
Build signals include parser users linking to the decoder implementation. Runtime tests should include valid DER/BER fixtures, malformed length/tag encodings, truncated inputs, and action callback failure propagation.
