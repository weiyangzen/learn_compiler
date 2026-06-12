# Research: sources/linux/fs/dlm/user.h

## Purpose
This header declares DLM userspace-device support functions used by lock, AST, and lockspace code.

## Important APIs/Data Structures
It declares callback purge/delivery APIs, user subsystem init/exit, per-lockspace device deregistration, and userspace daemon availability checks.

## Control Flow
The expected flow is subsystem init, lockspace device registration elsewhere, callback queueing through `dlm_user_add_ast()`, callback purge during lock cleanup, device deregistration during lockspace release, and subsystem exit.

## Dependencies
The declarations depend on `struct dlm_lkb` and DLM callback flag/status types from internal headers.

## Integration Points
`main.c` calls init/exit. Lock and AST paths use callback helpers. Lockspace release uses device deregistration. Config/lockspace startup can use daemon availability to decide whether userspace support is ready.

## Risks
Callback helper calls are tied to lock lifetime and process cleanup; calling them after orphan/dead state is set must be avoided or internally filtered.

## Test/Build Signals
Build signals include prototype consistency. Runtime signals include successful miscdevice registration and callback delivery/purge behavior for user-owned locks.
