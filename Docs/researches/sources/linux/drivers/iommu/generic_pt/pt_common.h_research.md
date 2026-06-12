# Research: sources/linux/drivers/iommu/generic_pt/pt_common.h

## Purpose
This header defines the generic page-table format API expected from each hardware format and fills in common derived helpers after the format header has been included.

## Important APIs/Data Structures
The API includes `pt_attr_from_entry()`, `pt_can_have_leaf()`, `pt_clear_entries()`, dirty helpers, `pt_entry_num_contig_lg2()`, `pt_entry_oa()`, `pt_entry_oa_exact()`, `pt_install_leaf_entry()`, `pt_install_table()`, `pt_load_entry_raw()`, `pt_num_items_lg2()`, `pt_possible_sizes()`, `pt_table_item_lg2sz()`, `pt_table_pa()`, software-bit helpers, and `pt_load_entry()`.

## Control Flow
Most declarations are contract points implemented by format headers or defaults. The main inline runtime flow is `pt_load_entry()`, which calls `pt_load_entry_raw()` and resolves lower table pointers for table entries. Other helpers compute entry sizes, exact output addresses, table span sizes, and table pointers.

## Dependencies
It depends on `pt_defs.h`, `pt_fmt_defaults.h`, and format-defined `pt_*` macros already in scope. It uses `__va()` for physical-to-virtual table pointer conversion.

## Integration Points
`pt_iter.h` and `iommu_pt.h` consume this API rather than directly knowing hardware PTE layouts. Format headers map their functions to the `pt_*` names before this header is processed.

## Risks
The contract is macro-heavy and order-sensitive. Missing format functions may be supplied by defaults, but only when the default semantics match the hardware. Incorrect `pt_table_pa()` or `pt_entry_oa()` implementations corrupt all walking and map/unmap behavior.

## Test/Build Signals
KUnit direct format tests in `kunit_generic_pt.h` exercise these contract functions. Build failures during template instantiation usually indicate a missing or inconsistent format API definition.
