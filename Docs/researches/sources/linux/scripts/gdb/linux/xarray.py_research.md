# Research: sources/linux/scripts/gdb/linux/xarray.py

## Purpose
`xarray.py` provides minimal encoded-entry predicates for Linux XArray values used by other GDB helpers.

## Important APIs/Data Structures
The file exposes `xa_is_internal(entry)`, `xa_mk_internal(v)`, `xa_is_zero(entry)`, and `xa_is_node(entry)`. These helpers operate on `unsigned long` representations of encoded entries and constants from the Linux XArray encoding.

## Control Flow
Each helper casts the GDB value to `unsigned long` and tests low tag bits or a generated internal value. `xa_is_node()` combines the internal-entry predicate with a value threshold to distinguish encoded nodes from smaller internal sentinels.

## Dependencies
The module depends on GDB Python, `linux.utils.get_ulong_type()`, and `linux.constants` for consistency with generated kernel constants, although the current functions use hard-coded tag values.

## Integration Points
`mapletree.py` imports these helpers to interpret maple-tree roots and zero entries. The helpers can also be reused by other XArray-aware scripts.

## Risks
The implementation is intentionally narrow and assumes current XArray tag encodings. If the kernel changes internal-entry values or the zero-entry marker, lookups in dependent scripts can silently misclassify entries.

## Test/Build Signals
Validate with known null, zero, node, and non-node XArray entries in GDB. Dependent maple-tree lookups are the primary integration smoke test.
