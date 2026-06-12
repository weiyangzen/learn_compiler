# Research: sources/linux/security/selinux/include/avc_ss.h

## Purpose
`avc_ss.h` declares the security-server side of the AVC interface and the class/permission mapping structure used to align kernel object classes with policy-visible names.

## Important APIs/Data Structures
The public API is `avc_ss_reset(u32 seqno)`, used to reset AVC state at a new policy sequence number. `struct security_class_mapping` stores a class name and up to 32 permission names plus a terminator. `secclass_map[]` is declared as the external mapping table.

## Control Flow
Security-server code resets AVC state by calling `avc_ss_reset()` after policy changes. Policy/class mapping users iterate `secclass_map[]` until the final null name and then iterate each class permission list until null.

## Dependencies
The header depends only on `<linux/types.h>` and is paired with `classmap.h`, which defines `secclass_map[]`.

## Integration Points
`hooks.c` includes this header for AVC/security-server integration. Policy loading and generated constants depend on the class map matching SELinux class and permission definitions.

## Risks
The fixed permission array size is tied to `u32` permission bit width; adding more than 32 permissions to a class requires broader representation changes. Any mismatch between `secclass_map[]`, generated `flask.h`, and policy expectations can break access decisions.

## Test/Build Signals
Signals include successful policy load, AVC reset after policy reload, generated header consistency, and compile/link success for the single `secclass_map[]` definition.
