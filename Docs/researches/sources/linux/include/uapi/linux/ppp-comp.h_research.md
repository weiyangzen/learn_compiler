# Research: sources/linux/include/uapi/linux/ppp-comp.h

## Purpose
Defines PPP compression protocol option constants for CCP, BSD-Compress, Deflate, Predictor, and related packet-compression negotiation.

## Important APIs/Data Structures
Important constants include CCP packet codes, option lengths, compressor option identifiers (`CI_BSD_COMPRESS`, `CI_DEFLATE`, `CI_PREDICTOR_1`, `CI_MPPE`), BSD version/bits helpers, and Deflate method/window-size helpers.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: none found in this header. Representative enums: none found in this header. Representative macros: `_UAPI_NET_PPP_COMP_H`, `CCP_CONFREQ`, `CCP_CONFACK`, `CCP_TERMREQ`, `CCP_TERMACK`, `CCP_RESETREQ`, `CCP_RESETACK`, `CCP_MAX_OPTION_LENGTH`, `CCP_CODE`, `CCP_ID`, `CCP_LENGTH`, `CCP_HDRLEN`, `CCP_OPT_CODE`, `CCP_OPT_LENGTH`, `CCP_OPT_MINLEN`, `CI_BSD_COMPRESS`.

## Control Flow
PPP peers negotiate compression via CCP option packets; userspace daemons and kernel PPP compression modules interpret these constants to build, accept, reject, or configure compressor options.

## Dependencies
Standalone macro header with no external includes. Include guard: `_UAPI_NET_PPP_COMP_H`.

## Integration Points
Used by pppd, kernel PPP compressors, MPPE/Deflate/BSD negotiation code, and PPP link setup tooling.

## Risks
The values are protocol-visible on the wire. Helper macros pack bit fields, so mistakes can negotiate invalid compression settings or break interoperability with peer implementations.

## Test/Build Signals
Signals include PPP userspace compile tests, CCP negotiation tests, compressor module build coverage, and packet-level interop tests for BSD and Deflate options.
