# Research: sources/linux/include/uapi/linux/liveupdate.h

## Purpose
This header defines the `/dev/liveupdate` userspace ABI for creating/retrieving live-update sessions and preserving/restoring file descriptors across a kernel live update.

## Important APIs/data structures
- `LIVEUPDATE_IOCTL_TYPE` is the ioctl magic and `LIVEUPDATE_SESSION_NAME_LENGTH` fixes session names at 64 bytes including NUL.
- Device-level commands create and retrieve sessions: `LIVEUPDATE_IOCTL_CREATE_SESSION` and `LIVEUPDATE_IOCTL_RETRIEVE_SESSION`.
- Session-fd commands preserve, retrieve, and finish resources: `LIVEUPDATE_SESSION_PRESERVE_FD`, `LIVEUPDATE_SESSION_RETRIEVE_FD`, and `LIVEUPDATE_SESSION_FINISH`.
- Each ioctl struct begins with a `size` field for extensibility; known structs include create/retrieve session, preserve/retrieve fd with opaque token, and finish with reserved zero field.
- The documented errno mapping differentiates unsupported ioctl numbers, too-large nonzero extensions, unsupported field values, invalid fields, missing tokens, allocation failure, and overflow.

## Control flow
Before update, userspace creates a named session and preserves supported FDs with unique tokens. After update, it retrieves the named session, retrieves each FD by token, and finally calls finish so the kernel can release preserved resources. Struct extension is managed by passing a size and requiring unknown trailing bytes to be zero.

## Dependencies
The header depends on `linux/ioctl.h` and `linux/types.h`.

## Integration points
It integrates with a live update orchestrator, `/dev/liveupdate`, session file descriptors, FD-owning kernel subsystems such as memfd/KVM/iommufd/VFIO when supported, and userspace agents that coordinate pre-update and post-update resource ownership.

## Risks
The ABI is explicitly extensible, so callers must initialize all padding and reserved bytes to zero. Session names and tokens are the recovery linkage; collisions, truncation, or stale token handling can lose resources. Finish is a destructive ownership transition from preservation to restored use, so failure/retry behavior must be tested. The comments mention phase interactions such as prepare/freeze that are outside this header and must stay consistent with implementation.

## Test/build signals
Signals include ioctl number compile checks, struct-size compatibility tests with larger zeroed and nonzero trailing data, create/retrieve session tests by name, preserve/retrieve token tests, finish idempotence/failure tests, and live-update integration tests with representative preservable FDs.
