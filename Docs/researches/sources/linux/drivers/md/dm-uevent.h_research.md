# Research: sources/linux/drivers/md/dm-uevent.h

## Purpose

This header declares the Device Mapper uevent interface for path state notifications. It provides the path event enum, enabled-build prototypes, and disabled-build no-op stubs so callers can compile independent of `CONFIG_DM_UEVENT`.

## Important APIs/Data Structures

- `enum dm_uevent_type` defines `DM_UEVENT_PATH_FAILED` and `DM_UEVENT_PATH_REINSTATED`.
- When `CONFIG_DM_UEVENT` is enabled, the header declares `dm_uevent_init()`, `dm_uevent_exit()`, `dm_send_uevents()`, and `dm_path_uevent()`.
- When disabled, inline stubs return success for init and do nothing for exit, send, and path event requests.

## Control Flow

- DM core initialization can call `dm_uevent_init()` without conditional compilation; it becomes a real slab-cache setup only when uevents are enabled.
- Targets can call `dm_path_uevent()` for path transitions; disabled builds compile the call away through an inline empty function.
- Event flushing code can call `dm_send_uevents()` uniformly; disabled builds leave lists untouched by this stub, so callers must already be consistent with whether events are ever queued.

## Dependencies

- The prototypes reference `struct list_head`, `struct kobject`, `struct dm_target`, and the enum defined in this header.
- Real implementations live in `dm-uevent.c` and are included only under the corresponding config option.

## Integration Points

- This header is the interface between path-managing DM targets and the DM/kobject uevent implementation.
- It supports conditional builds by hiding the implementation behind `CONFIG_DM_UEVENT`, allowing DM modules that include the header to build even without uevent support.

## Risks

- The disabled stubs drop notifications completely, so behavior differences are expected between enabled and disabled configurations.
- Because disabled `dm_send_uevents()` is a no-op, callers must not allocate events through another path when `CONFIG_DM_UEVENT` is off.
- Adding new event types requires synchronized updates to this enum and the implementation's event-name mapping.

## Test/Build Signals

- Build signal: both enabled and disabled `CONFIG_DM_UEVENT` configurations should compile callers without additional ifdefs.
- Runtime signal: enabled builds should produce path uevents; disabled builds should have no path uevent side effects and should still initialize DM successfully.
