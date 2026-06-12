# Research: sources/linux/drivers/gpu/drm/xe/xe_uc_fw_types.h

## Purpose
`xe_uc_fw_types.h` defines the uC firmware state machine, firmware type enum, version records, and `struct xe_uc_fw` storage used by GuC/HuC/GSC firmware loading.

## Important APIs/Data Structures
`enum xe_uc_fw_status` encodes lifecycle states from unsupported/uninitialized/disabled through selected, missing/error, available, init/load failures, loadable, transferred, running, and preloaded. `enum xe_uc_fw_type` identifies GuC, HuC, and GSC. `struct xe_uc_fw_version` stores branch, major, minor, patch, and build. `struct xe_uc_fw` stores type, status, path, override flags, version policy, blob size, BO, header-layout flags, RSA/uCode/CSS/private-data sizes, and build type.

## Control Flow
No executable flow is defined, but the comment diagram documents intended status transitions across init, fetch, prepare, and upload phases. The union exposing read-only `status` and private mutable `__status` enforces convention around status mutation.

## Dependencies
The header includes `<linux/types.h>` and forward-declares `struct xe_bo`.

## Integration Points
Firmware request/upload code mutates these fields. GuC/HuC/GSC component code embeds a `struct xe_uc_fw` in their own objects. Debug output and status predicates from `xe_uc_fw.h` interpret the enum ordering and stored metadata.

## Risks
The FIXME notes the state machine is complex. Predicate helpers rely on enum ordering, and the public/private status union relies on convention rather than compiler-enforced write protection outside firmware loading code. Adding firmware types or statuses requires table, helper, and parser updates.

## Test/Build Signals
Compile-time signal is availability of shared types. Runtime signals are coherent status transitions in firmware logs/debugfs and correct handling of disabled, missing, loadable, transferred, running, and preloaded states.
