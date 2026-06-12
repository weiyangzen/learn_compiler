# Research: sources/linux/drivers/scsi/libfc/fc_libfc.h

## Purpose

`fc_libfc.h` is the private libfc header shared by the libfc implementation files. It centralizes debug logging flags/macros, declares global FC-4 provider tables and provider locks, exposes internal setup/teardown routines, and prototypes common helpers that are not all part of the public `<scsi/libfc.h>` API.

## Important APIs/data structures

- Logging bit flags cover general libfc, lport, discovery, rport, FCP, exchange manager, exchange, and SCSI categories.
- `FC_CHECK_LOGGING()` and typed macros such as `FC_LPORT_DBG()`, `FC_RPORT_DBG()`, `FC_FCP_DBG()`, and `FC_SCSI_DBG()` gate `pr_info()` diagnostics on `fc_debug_logging`.
- Provider declarations expose `fc_active_prov[]`, `fc_passive_prov[]`, `fc_prov_mutex`, `fc_rport_t0_prov`, `fc_lport_els_prov`, and `fc_rport_fcp_init`.
- Internal function prototypes include FCP DDP helpers, module setup/destroy functions for exchange manager/rport/FCP, `fc_els_resp_type()`, lport provider-list helpers, and `fc_copy_buffer_to_sglist()`.

## Control flow

The header has no runtime control flow, but it shapes control flow across the subsystem. Compile-time macros wrap debug statements so categories are checked at each call site. Provider tables declared here are initialized in `fc_libfc.c` and consumed by lport/rport dispatch. Setup prototypes allow `fc_libfc.c` to initialize subsystems in module init order, while lport/rport/FCP files use shared prototypes without exposing everything through public headers.

## Dependencies

The declarations assume public libfc types such as `struct fc_lport`, `struct fc_fcp_pkt`, `struct fc4_prov`, `struct fc_frame`, and FC protocol enums have already been introduced by included public headers in source files. The macros depend on kernel logging and FC sequence/exchange helpers when printing FCP exchange IDs.

## Integration points

Every file in this work item includes or depends on this header directly or indirectly. `fc_fcp.c` uses FCP logging and DDP prototypes. `fc_lport.c` uses lport logging, ELS provider symbols, and provider configuration helpers. `fc_rport.c` uses rport logging and provider-table declarations. `fc_libfc.c` provides the global definitions promised here.

## Risks

The FCP debug macro dereferences packet, sequence, and exchange fields when logging is enabled, so callers must only use it with initialized packet context. Provider arrays are global shared state; mismatched declarations or incorrect table indexing can affect frame dispatch and PRLI negotiation across all lports. Because this is a private header, adding public-facing dependencies here can unintentionally couple implementation files.

## Test/build signals

Primary signals are compile-time: all libfc source files should resolve the logging macros, provider declarations, and setup/helper prototypes without duplicate definitions. Runtime logging can be checked by setting the `debug_logging` module parameter and observing category-specific messages for lport, rport, FCP, exchange, and SCSI paths.
