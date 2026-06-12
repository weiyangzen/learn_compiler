# Research: sources/linux/include/linux/lsm/bpf.h

## Purpose
Defines the BPF LSM portion of generic LSM property storage.

## Important APIs/Data Structures
`struct lsm_prop_bpf` contains a `u32 secid` only when `CONFIG_BPF_LSM` is enabled.

## Control Flow
There is no local control flow. The structure provides a conditional field for generic property aggregation.

## Dependencies
Includes `linux/types.h` for `u32`.

## Integration Points
Used by common LSM property code where BPF LSM may contribute or consume a security identifier.

## Risks
The field is configuration-dependent, so unconditional access will fail in non-BPF-LSM builds. Consumers must define semantics for `secid` consistently with BPF LSM policy.

## Test/Build Signals
Build coverage with `CONFIG_BPF_LSM=y` and disabled configurations is important. Runtime signals are correct secid transfer through property hooks.
