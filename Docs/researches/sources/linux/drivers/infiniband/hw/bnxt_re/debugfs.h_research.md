# Research: sources/linux/drivers/infiniband/hw/bnxt_re/debugfs.h

## Purpose
`debugfs.h` declares the debugfs entry points and parameter binding structures used by `bnxt_re` debugfs support.

## Important APIs/Data Structures
- Public helpers manage QP files, per-device directories, and global debugfs root registration.
- `CC_CONFIG_GEN_EXT()` encodes congestion-control generation/extension identifiers; `CC_CONFIG_GEN0_EXT0` names the only supported generation in the implementation.
- `BNXT_RE_CC_PARAM_GEN0` fixes the number of generation-0 CC files at 14.
- `struct bnxt_re_cc_param` stores an `rdev`, dentry, offset, and encoded generation for one CC file.
- `enum bnxt_re_cq_coal_types` enumerates CQ coalescing debugfs tunables: buffer max time, normal max buffer, during max buffer, ring idle mode, enable, and count.
- `struct bnxt_re_cq_coal_param` and `struct bnxt_re_dbg_cq_coal_params` bind CQ coalescing files to `rdev` and offsets.

## Control Flow
The header has no runtime flow. Its declarations define the objects allocated and consumed by `debugfs.c` when constructing per-device debugfs trees.

## Dependencies
The structs refer to `struct bnxt_re_dev` and `struct dentry`, so users must include this in a context where the driver and debugfs types are declared. The enum values must stay aligned with the string table and switch statements in `debugfs.c`.

## Integration Points
Driver lifecycle code can call the declared functions without knowing debugfs internals. `bnxt_re_dev` stores pointers to the allocated config parameter arrays, so this header forms the contract between the central device object and the debugfs implementation.

## Risks
- Any change to `BNXT_RE_CC_PARAM_GEN0` must match the name table and mapping logic in `debugfs.c`.
- The CQ coalescing enum order is used as an array index and switch discriminator; reordering has user-visible file semantics.
- Because this is an internal header, missing forward declarations can surface as compile errors depending on include order.

## Test/Build Signals
Compiler errors catch signature drift between callers and `debugfs.c`. Runtime validation comes from per-device debugfs creation/removal and exercising every file created from the CC and CQ coalescing arrays.
