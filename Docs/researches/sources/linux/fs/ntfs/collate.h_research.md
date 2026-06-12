# Research: sources/linux/fs/ntfs/collate.h

## Purpose
`collate.h` declares NTFS collation support and provides a fast predicate for checking whether a collation rule is supported by this driver.

## Important APIs/data structures
- `ntfs_is_collation_rule_supported(__le32 cr)` returns true for binary, filename, NTOFS ULONG, and NTOFS ULONGS rules within expected NTFS numeric ranges.
- `ntfs_collate(...)` is declared as the generic comparator.
- Depends on `struct ntfs_volume` from `volume.h`.

## Control flow
- The inline support check first rejects values outside the explicit supported constants, then verifies the numeric value falls into the known NTFS ranges `0x00..0x02` or `0x10..0x13`.
- Callers that pass the support check can dispatch to `ntfs_collate`.

## Dependencies
- Includes `volume.h` for collation constants and volume type definitions.
- The implementation lives in `collate.c`.

## Integration points
- Used by index and directory code to validate index root/allocation collation rules before comparing keys.
- Protects callers from passing unsupported rules into the dispatcher.

## Risks
- The condition combines `unlikely` and explicit comparisons in a dense expression; future rule additions could be easy to get wrong.
- Support does not imply the specific data buffer for that rule is structurally valid; comparators still need length/content validation.

## Test/build signals
- Build should ensure all `COLLATION_*` constants are in scope.
- Tests should check each supported constant, nearby unsupported values, and that supported checks agree with `ntfs_collate` switch behavior.
