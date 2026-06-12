# Research: sources/linux/drivers/scsi/libfc/fc_libfc.c

## Purpose

`fc_libfc.c` is the core module glue for libfc. It initializes and tears down major libfc subsystems, owns global FC-4 provider tables, exposes logging configuration, maintains the list of registered local ports, provides common frame-header helpers, and supplies a scatterlist copy helper used by FCP and BSG receive paths.

## Important APIs/data structures

- `fc_debug_logging` is the module parameter backing the logging macros declared in `fc_libfc.h`.
- `fc_active_prov[]` and `fc_passive_prov[]` map FC-4 types to providers that initiate PRLI/send requests or receive frames; defaults include type 0, FCP initiator, and ELS.
- `fc_prov_mutex` protects provider table updates and the `fc_local_ports` list.
- `fc_lport_notifier_head` is exported for add/delete local-port notifications.
- Exported helpers include `fc_copy_buffer_to_sglist()`, `fc_fill_hdr()`, `fc_fill_reply_hdr()`, `fc_lport_iterate()`, `fc_fc4_register_provider()`, and `fc_fc4_deregister_provider()`.

## Control flow

Module initialization calls `fc_setup_fcp()`, then `fc_setup_exch_mgr()`, then `fc_setup_rport()`, unwinding in reverse on failure. Module exit destroys FCP, exchange manager, and rport support. Provider registration validates the FC-4 type, selects the active or passive table based on whether `prov->recv` is present, and rejects occupied slots. Deregistration clears the selected provider pointer under the mutex and waits for RCU readers.

`fc_copy_buffer_to_sglist()` walks a scatterlist while tracking remaining entries and offset, maps one page at a time with `kmap_atomic()`, optionally updates a CRC over the source buffer, copies bytes, and returns the number copied. `fc_fill_hdr()` builds a reply/continuation FC header from an input frame, swaps source/destination IDs, propagates sequence metadata, handles final-frame fill and EOF, and preserves encapsulation. `fc_fill_reply_hdr()` starts the next sequence when possible and calls `fc_fill_hdr()` with response flags.

## Dependencies

This file depends on Linux module infrastructure, mutexes, notifier chains, scatterlists, atomic page mapping, CRC32, and `<scsi/libfc.h>`. It also calls subsystem setup/teardown functions implemented in other libfc files and uses frame/sequence helpers from `fc_encode.h` and public FC headers.

## Integration points

Local-port code calls `fc_fc4_add_lport()` and `fc_fc4_del_lport()` to publish lport lifecycle events. Lport receive dispatch uses `fc_passive_prov[]`, while rport PRLI negotiation uses active/passive provider tables. FCP receive and BSG passthrough use `fc_copy_buffer_to_sglist()` to place payloads into SCSI scatterlists. Many ELS handlers use `fc_fill_reply_hdr()` for accepted/rejected responses.

## Risks

Provider-table changes are RCU-visible but serialized by `fc_prov_mutex`; missing `synchronize_rcu()` would risk module unload races, so deregistration correctness matters. `fc_copy_buffer_to_sglist()` mutates caller-owned `nents` and `offset`, so callers must initialize and preserve those fields correctly across multi-frame responses. Header fill logic embeds FC padding and sequence assumptions; misuse on fragmented or non-final frames can produce malformed frames.

## Test/build signals

Build signals include successful libfc module linking against FCP, exchange-manager, and rport setup symbols. Runtime signals include module load/unload without leaked providers, successful FC-4 provider registration/deregistration, notifier delivery for lport add/delete, correct multi-frame BSG payload copies, and valid reply headers in ELS/CT exchanges.
