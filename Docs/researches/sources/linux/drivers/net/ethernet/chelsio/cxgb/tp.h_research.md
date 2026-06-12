# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/tp.h

## Purpose

`tp.h` declares the Transport Processor interface and MIB counter layout for the T1/T2 `cxgb` driver. It lets adapter setup, interrupt handling, and feature-control code operate on an opaque TP module through `struct petp`.

## Important APIs/data structures

`TP_MAX_RX_COALESCING_SIZE` defines the maximum RX coalescing size as `16224U`.

`struct tp_mib_statistics` describes IP and TCP counters as hardware-style high/low 32-bit words plus scalar reassembly and TCP state counters. It includes IP receive/header/address/protocol/discard/deliver/output/no-route/reassembly fields and TCP active/passive opens, failures, resets, current established count, segment counters, retransmits, input errors, and RTO bounds.

The public API declares creation/destruction, interrupt disable/enable/clear/handler functions, checksum offload setters, and `t1_tp_reset`.

## Control flow

This header has no executable control flow. It describes the expected TP lifecycle: create the opaque object, reset/configure it with `tp_params` and TP clock, enable interrupts during adapter bring-up, service or clear interrupt causes through the interrupt APIs, optionally update checksum offload bits, then disable and destroy during teardown.

## Dependencies

The header includes `common.h` for `adapter_t` and related driver types. It forward declares `struct petp` and `struct tp_params`, keeping the implementation private to `tp.c` and callers that own adapter parameters.

## Integration points

`subr.c` uses this interface in module allocation, hardware initialization, interrupt enable/disable/clear, slow interrupt handling, and teardown. Any netdev feature path that changes IP/TCP checksum offload can integrate through the checksum setter APIs.

## Risks

The MIB structure must match hardware layout exactly; field order or width changes would break bulk reads or diagnostics. The opaque `petp` type prevents accidental direct access, but it also means lifecycle ordering issues are only caught at runtime. `TP_MAX_RX_COALESCING_SIZE` is a protocol/hardware boundary value and should remain aligned with SGE and TP constraints.

## Test/build signals

Compilation verifies API consumers can see `adapter_t` and prototypes. Runtime signals include successful TP reset, correct interrupt masking, no unresolved references to `t1_tp_*`, valid IP/TCP MIB readings if collected by consumers, and checksum offload behavior that matches adapter feature state.
