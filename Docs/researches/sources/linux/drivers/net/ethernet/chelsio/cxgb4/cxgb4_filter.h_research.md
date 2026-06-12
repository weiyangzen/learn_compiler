# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_filter.h

## Purpose

`cxgb4_filter.h` is the local interface header for the cxgb4 filter subsystem. It exposes the filter reply handlers, filter work-request helpers, cleanup helpers, hash-filter initialization, exact-match classification, and ethtool filter lifecycle hooks used by the broader Chelsio driver.

The header intentionally contains no data-structure definitions of its own beyond `WORD_MASK`; it relies on cxgb4 core types and CPL message types being visible through the including translation units.

## Important APIs and Data Structures

- `WORD_MASK`: `0xffffffff`, used by the filter implementation for 32-bit TCB field writes.
- `filter_rpl(struct adapter *adap, const struct cpl_set_tcb_rpl *rpl)`: handles firmware replies for regular/high-priority filter set/delete work requests.
- `hash_filter_rpl(struct adapter *adap, const struct cpl_act_open_rpl *rpl)`: handles active-open replies used to install hash filters.
- `hash_del_filter_rpl(struct adapter *adap, const struct cpl_abort_rpl_rss *rpl)`: handles abort replies used to delete hash filters.
- `clear_filter(struct adapter *adap, struct filter_entry *f)`: releases per-filter resources and zeros a filter entry.
- `set_filter_wr(struct adapter *adapter, int fidx)`: emits a firmware work request to install a filter at a software index.
- `delete_filter(struct adapter *adapter, unsigned int fidx)`: validates and deletes an existing filter by index.
- `writable_filter(struct filter_entry *f)`: shared lock/pending guard used before mutation.
- `clear_all_filters(struct adapter *adapter)`: teardown helper for all regular, high-priority, server, and hash filters.
- `init_hash_filter(struct adapter *adap)`: validates T6 hash-filter hardware configuration and enables the adapter flag.
- `is_filter_exact_match(struct adapter *adap, struct ch_filter_specification *fs)`: determines whether a filter can be installed in the hash/exact-match region.
- `cxgb4_cleanup_ethtool_filters()` and `cxgb4_init_ethtool_filters()`: ethtool-filter lifecycle hooks declared here but implemented elsewhere in the driver.

The declared types are `struct adapter`, `struct filter_entry`, `struct ch_filter_specification`, and CPL structs from `t4_msg.h`.

## Control Flow

This header is consumed by `cxgb4_filter.c` for self-prototypes and by `cxgb4_main.c` for integration. During adapter initialization, main code can call `init_hash_filter()` after capabilities and register configuration have been discovered. During runtime, firmware event queue processing calls the three reply handlers declared here. During server-filter setup/removal, main code can use `writable_filter()`, `set_filter_wr()`, `delete_filter()`, and `clear_filter()` without knowing the full filter implementation internals.

During teardown, `clear_all_filters()` is the exported bulk cleanup entry point. Ettool filter state is initialized and cleaned through the declared ethtool helpers as part of adapter resource setup and release.

## Dependencies

- Includes `t4_msg.h` for CPL reply/request type declarations used directly in prototypes.
- Depends on `struct adapter`, `struct filter_entry`, and `struct ch_filter_specification` declarations from the broader cxgb4 header graph. The header does not include `cxgb4.h`, so include order or prior declarations in includers matter.
- All functions are implemented in `cxgb4_filter.c` except the ethtool lifecycle hooks, which are integrated from other cxgb4 code.

## Integration Points

- `cxgb4_main.c` includes this header to dispatch firmware event queue CPLs to the filter subsystem and to clean filters during PCI remove.
- `cxgb4_filter.c` includes this header to keep exported prototypes consistent with definitions.
- Ettool and traffic-control offload code can use this header to share filter installation/deletion and exact-match decisions without directly depending on private static helpers.

## Risks

- Because `struct adapter`, `struct filter_entry`, and `struct ch_filter_specification` are not declared here, this header depends on includers already having the correct declarations through other includes. Include-order changes can expose compilation failures.
- The small API surface hides asynchronous behavior. Callers of `set_filter_wr()` and `delete_filter()` need to understand that completion happens later through reply handlers.
- `clear_filter()` zeroes the full filter entry in the implementation, so any caller retaining pointers to fields inside `struct filter_entry` after cleanup would be unsafe.
- `WORD_MASK` is generic and un-namespaced within this header; accidental macro conflicts are possible if included with another definition.

## Test and Build Signals

- A successful build confirms that `t4_msg.h` and prior cxgb4 includes provide all prototype types to each including file.
- Link-time signals verify that `cxgb4_cleanup_ethtool_filters()` and `cxgb4_init_ethtool_filters()` are provided elsewhere.
- Runtime smoke signals are successful adapter initialization with ethtool filters initialized, firmware event queue replies reaching the declared handlers, and remove/shutdown paths calling `clear_all_filters()` without leaks or stuck pending filters.
