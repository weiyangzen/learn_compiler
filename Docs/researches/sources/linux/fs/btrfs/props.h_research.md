# Research: sources/linux/fs/btrfs/props.h

## Purpose
This header declares the public Btrfs inode-property interface. It lets other Btrfs code initialize property handlers, validate and set property xattrs, load properties from disk, and inherit parent properties during inode creation.

## Important APIs/Data Structures
- `btrfs_props_init()` initializes the property handler table at module/filesystem setup time.
- `btrfs_set_prop()` sets or removes a property xattr within a transaction and applies its in-memory effect.
- `btrfs_validate_prop()` validates property name and value for a target inode.
- `btrfs_ignore_prop()` checks whether a valid property should be omitted for a target inode.
- `btrfs_load_inode_props()` loads all supported properties for an inode from a supplied B-tree path.
- `btrfs_inode_inherit_props()` propagates inheritable properties from a parent inode to a new inode.
- The header forward-declares `btrfs_inode`, `btrfs_path`, and `btrfs_trans_handle`.

## Control Flow
Callers first rely on `btrfs_props_init()` having populated the handler registry. Xattr-facing paths typically validate a name/value pair, optionally ask whether it should be ignored, then set it through `btrfs_set_prop()`. Inode load paths call `btrfs_load_inode_props()` with a path positioned for property scanning. New inode creation calls `btrfs_inode_inherit_props()` inside the active transaction.

## Dependencies
The header itself only requires Linux type and compiler type definitions. Its function signatures tie it to Btrfs inode, path, and transaction types without including their full definitions.

## Integration Points
- Used by xattr handling for property validation and mutation.
- Used by inode initialization to replay persisted property state into runtime inode flags.
- Used by file and directory creation to inherit parent property policy.
- Transaction-aware APIs ensure property xattr changes participate in Btrfs metadata updates.

## Risks
- `btrfs_ignore_prop()` is meaningful only after successful validation; the implementation asserts this precondition.
- Callers must pass a valid transaction to mutating/inheritance APIs.
- `btrfs_load_inode_props()` depends on the caller supplying a suitable reusable path and expects the implementation to release it.
- Property semantics are handler-defined, so new handlers must preserve the validation/apply/extract/ignore contract.

## Test/Build Signals
- Compile-time validation checks that all external call sites agree on prototypes and forward-declared types.
- Runtime coverage should include xattr set/remove, inode property loading, property inheritance, ignored-property decisions, and initialization ordering before property lookup.
- Error-path signals include validation failures, transaction/xattr failures, and load-time warnings from handler apply failures.
