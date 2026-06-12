# Research: sources/linux/include/net/rstreason.h

## Purpose
Defines the enumerated reasons a TCP reset may be generated and a helper that converts invalid socket lookup results to reset reasons.

## Important APIs/Data Structures
`DEFINE_RST_REASON`, `enum sk_rst_reason`, and the inline lookup-to-reset-reason mapper.

Source inventory: 0 structs, 1 enums, 0 callback typedefs, 1 macros, and 1 function declarations or inline helpers. Representative structs: none found in this header. Representative enums: `sk_rst_reason`. Representative macros: `DEFINE_RST_REASON`. Representative functions/helpers: `sk_rst_convert_drop_reason`.

## Control Flow
Protocol code passes a specific enum value when sending a reset; the macro list keeps symbolic names and trace/string variants aligned, and the helper maps socket lookup failure reasons to reset reasons.

## Dependencies
The header includes `<net/dropreason-core.h>`, `<uapi/linux/mptcp.h>`. Its include guard is `_LINUX_RSTREASON_H`. No major conditional compilation branch is visible in this header.

## Integration Points
Used by request-socket reset callbacks, TCP reset generation, tracing, diagnostics, and packet drop/reject paths.

## Risks
Reason enums are diagnostic ABI-like data for tracing and observability. Reordering or collapsing reasons loses precision and can break consumers expecting stable names.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/rstreason.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
