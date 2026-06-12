# Research: sources/linux/include/linux/lsm/apparmor.h

## Purpose
Defines the AppArmor portion of generic LSM property storage exposed to other subsystems.

## Important APIs/Data Structures
Forward-declares `struct aa_label`. `struct lsm_prop_apparmor` contains `struct aa_label *label` only when `CONFIG_SECURITY_APPARMOR` is enabled; otherwise it is empty.

## Control Flow
There is no local runtime flow. Generic LSM property code can carry an AppArmor label pointer when AppArmor is configured.

## Dependencies
No headers are included; the AppArmor label type is forward-declared to keep coupling minimal.

## Integration Points
Used by aggregate LSM property structures that need to hold per-LSM object or subject labels without including AppArmor internals.

## Risks
The structure layout changes with configuration. Code must not assume `label` exists unless guarded by `CONFIG_SECURITY_APPARMOR`.

## Test/Build Signals
Build both AppArmor-enabled and disabled configurations. Runtime validation is through correct label propagation in generic LSM property users.
