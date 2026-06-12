# Research: sources/linux/drivers/iommu/generic_pt/pt_fmt_defaults.h

## Purpose
This header supplies default implementations for optional generic page-table format functions when a hardware format does not provide specialized behavior.

## Important APIs/Data Structures
Defaults cover `pt_table_item_lg2sz()`, `pt_pgsz_lg2_to_level()`, non-contiguous entry sizing, no-op dirty tracking, `pt_item_oa()`/`pt_entry_oa()` derivation, `pt_max_oa_lg2()`, `pt_has_system_page_size()`, `pt_possible_sizes()`, `pt_full_va_prefix()`, `pt_clear_entries()`, software-bit fallbacks, and `pt_check_install_leaf_args()`.

## Control Flow
The header uses preprocessor conditionals to define only missing functions. Runtime helpers compute table item sizes from granule/table memory constants, zero table entries with 32- or 64-bit stores, implement optional software-bit acquire/release operations, and validate leaf alignment/size before format installation.

## Dependencies
It depends on `pt_defs.h`, Linux log2 helpers, and format constants such as `PT_GRANULE_LG2SZ`, `PT_TABLEMEM_LG2SZ`, `PT_ITEM_WORD_SIZE`, and `PT_MAX_OUTPUT_ADDRESS_LG2`.

## Integration Points
`pt_common.h` includes this header after a format has had a chance to define specialized functions. It lets simple formats avoid duplicating generic behavior while still satisfying the full contract consumed by `pt_iter.h` and `iommu_pt.h`.

## Risks
Defaults are only safe for formats with regular radix geometry, no dirty support, no special full-VA prefix, and no custom contiguous encoding. The software-bit fallback calls an undefined `__pt_no_sw_bit()` to catch unsupported usage.

## Test/Build Signals
Build success shows all required format hooks are available either directly or through defaults. KUnit format tests validate page-size math, clearing behavior, dirty capability, and software-bit availability for each format.
