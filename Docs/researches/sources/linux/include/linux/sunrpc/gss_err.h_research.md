# Research: sources/linux/include/linux/sunrpc/gss_err.h

## Purpose
Defines GSS-API status code constants, flag bits, and field extraction macros used by SUNRPC GSS mechanisms.

## Important APIs/data structures
`OM_uint32`, context flags such as `GSS_C_CONF_FLAG`, credential usage constants, status type constants, `GSS_ERROR()`, `GSS_CALLING_ERROR()`, `GSS_ROUTINE_ERROR()`, `GSS_SUPPLEMENTARY_INFO()`, major status values, and field extraction macros are the key definitions.

## Control flow
There is no runtime control flow beyond macro evaluation. GSS operations return combined major status values that callers test with masks and extract into status fields.

## Dependencies
Self-contained integer macro header consumed by GSS and Kerberos code.

## Integration points
Used by RPCSEC_GSS mechanism implementations and error handling for credential/context/token failures.

## Risks
Constants mirror external GSS specifications; changing bit offsets or masks would break interoperability. Macros expect status words, not errno values.

## Test/build signals
Build coverage of GSS mechanisms and runtime RPCSEC_GSS error paths, especially expired credentials, bad MICs, and continuation-needed setup flows, are useful signals.
