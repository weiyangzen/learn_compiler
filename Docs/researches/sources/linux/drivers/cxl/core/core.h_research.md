# Research: sources/linux/drivers/cxl/core/core.h

## Purpose
Declares internal interfaces, common helper types, conditional stubs, and subsystem-wide utility macros used across the CXL core implementation.

## Important APIs/data structures
- `enum cxl_detach_mode` and `struct cxl_region_context`.
- Region-facing declarations such as `cxl_decoder_detach()`, `cxl_dpa_to_region()`, `cxl_dpa_to_hpa()`, and region attribute macros.
- `struct cxl_rwsem cxl_rwsem`: shared locking contract for region/HPA and DPA mutations.
- Inline topology helpers `port_to_host()` and `dport_to_host()`.
- RAS, feature, mailbox, debugfs, HDM, and poison-related declarations and conditional stubs.

## Control flow
This header encodes control-flow contracts rather than executing logic. `#ifdef CONFIG_CXL_REGION`, `CONFIG_CXL_RAS`, and `CONFIG_CXL_FEATURES` determine whether callers bind to real implementations or no-op stubs. Inline host-resolution helpers normalize how ports and downstream ports map back to a host device. `cxl_rwsem` documents the locking order expected around address-space and DPA changes.

## Dependencies
- Pulls in mailbox declarations, rwsem support, and a wide set of forward-declared CXL types.
- Assumes inclusion from core CXL translation units rather than public external users.

## Integration points
- Included by internal CXL core sources such as `atl.c` and `cdat.c`.
- Bridges optional subsystem pieces by providing declarations when features are enabled and harmless stubs otherwise.

## Risks
- Because this header mixes declarations, macros, and fallback stubs, config-dependent behavior can change silently at compile time.
- Callers must honor the documented lock semantics around `cxl_rwsem`; the header provides the contract but cannot enforce it.
- Attribute macros collapse to `NULL`/empty forms when region support is disabled, so call sites must tolerate absent region interfaces.

## Test/build signals
- Compile-time consistency is the primary signal: many CXL core files rely on these declarations and stubs.
- Runtime effects are indirect, surfacing as region, RAS, or feature behavior depending on config.
