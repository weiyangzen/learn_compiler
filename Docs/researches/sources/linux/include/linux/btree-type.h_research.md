# Research: sources/linux/include/linux/btree-type.h

## Purpose
Template header that generates typed B+tree wrappers for a selected key type, suffix, key width, and geometry using preprocessor configuration from the including file.

## Important APIs/Data Structures
The including file defines `BTREE_TYPE_SUFFIX`, `BTREE_TYPE_BITS`, `BTREE_TYPE_GEO`, and `BTREE_KEYTYPE`. This header emits a typed head structure, init/destroy/merge, lookup/insert/update/remove, last/get_prev, visitor and grim visitor wrappers, and a typed visitor callback typedef.

## Control Flow
Generated inline functions convert or cast the typed key to `unsigned long *` depending on `BITS_PER_LONG > BTREE_TYPE_BITS`, then delegate to generic B-tree operations. Visitor wrappers pass a generated adapter function.

## Dependencies
Requires the generic B-tree API and mempool/GFP types to be visible before inclusion.

## Integration Points
Included by `btree.h` to instantiate suffix-specific APIs such as the unsigned-long wrapper.

## Risks
This is intentionally not include-guarded because it is a template. Incorrect macro setup before inclusion generates wrong names, geometry, or unsafe key casting.

## Test/Build Signals
Compile-time instantiation is the main signal. Cross-architecture builds are important because key conversion differs by word size.
