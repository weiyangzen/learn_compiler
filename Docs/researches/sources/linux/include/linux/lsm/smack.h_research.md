# Research: sources/linux/include/linux/lsm/smack.h

## Purpose
Defines the Smack portion of generic LSM property storage.

## Important APIs/Data Structures
Forward-declares `struct smack_known`. `struct lsm_prop_smack` contains `struct smack_known *skp` only under `CONFIG_SECURITY_SMACK`.

## Control Flow
There is no executable flow. The type conditionally carries a pointer to Smack's global label representation.

## Dependencies
No headers are included; only a forward declaration is needed.

## Integration Points
Used by generic LSM property structures and hooks that must carry Smack labels alongside other LSM properties.

## Risks
Configuration changes alter structure contents. Pointer lifetime is owned by Smack label management, so generic users must not free it.

## Test/Build Signals
Build with Smack enabled and disabled. Runtime signals include correct label propagation and no invalid dereferences in generic property paths.
