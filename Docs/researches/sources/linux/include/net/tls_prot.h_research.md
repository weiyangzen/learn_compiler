# Research: sources/linux/include/net/tls_prot.h

## Purpose
This header defines protocol constants used by the in-kernel TLS implementation: content types, versions, record alert values, and change-cipher-spec identifiers.

## Important APIs/Data Structures
- The first enum defines TLS content types such as `TLS_RECORD_TYPE_DATA`, `TLS_RECORD_TYPE_ALERT`, `TLS_RECORD_TYPE_HANDSHAKE`, `TLS_RECORD_TYPE_CCS`, and TLS 1.3 `TLS_RECORD_TYPE_ACK`.
- The version enum assigns SSL 3.0 through TLS 1.3 wire-version constants.
- Alert-related enums define `TLS_ALERT_LEVEL_WARNING`, `TLS_ALERT_LEVEL_FATAL`, and `TLS_ALERT_DESC_CLOSE_NOTIFY`.
- `TLS_CIPHER_AES_GCM_128_IV_SIZE` records a cipher-specific IV size used by older TLS paths.

## Control Flow
There is no executable control flow. TLS record parsing and construction code uses the constants to classify incoming records, format outgoing record headers, recognize close-notify alerts, and select version-specific behavior.

## Dependencies
The header is self-contained and depends only on shared agreement with TLS UAPI and kTLS implementation code about numeric wire values.

## Integration Points
`net/tls.h`, TLS receive parsing, TLS transmit record formation, alert handling, and ULP setup consume these constants. They are the protocol-number bridge between socket-level kTLS code and TLS wire encoding.

## Risks
The values are wire-protocol ABI. Changing them would break interoperability. The header does not encode full TLS version negotiation or cipher metadata, so users must avoid treating these constants as validation by themselves.

## Test/Build Signals
Build signal is inclusion by TLS core. Runtime tests should verify record type parsing, version acceptance/rejection, close-notify handling, and TLS 1.3 record-type behavior.
