# Research: sources/linux/drivers/s390/cio/eadm_sch.h

## Purpose
`eadm_sch.h` defines the private per-subchannel state and accessors for the EADM subchannel driver.

## Important APIs and Data Structures
- Defines `struct eadm_private` containing `union orb orb`, `enum { EADM_IDLE, EADM_BUSY, EADM_NOT_OPER } state`, `struct subchannel *sch`, `struct list_head head`, `struct timer_list timer`, and `struct completion *completion`.
- Provides `get_eadm_private()` and `set_eadm_private()` wrappers around device driver data.

## Control Flow
- This header has no executable control flow; it supports `eadm_sch.c` probe/start/interrupt/remove flows.
- The `completion` pointer is used only during quiesce to wait for a busy operation to finish or clear.

## Dependencies
- Depends on `orb.h` for the EADM ORB definition and on common kernel structures for list, timer, and completion use through including C files.
- Assumes `struct subchannel` device data stores an `eadm_private` pointer.

## Integration Points
- The EADM CSS driver uses this structure for all ADM subchannel state.
- `eadm_start_aob()` and interrupt handling coordinate through `state` and `completion`.

## Risks
- `state` is not self-synchronizing; callers must hold the correct lock when reading or writing it.
- The private pointer accessor hides casts from `dev_get_drvdata()`, so type correctness depends on only the EADM driver setting this data.

## Test/Build Signals
- Build coverage is mostly through `eadm_sch.c`.
- Useful checks are that probe initializes every field before list insertion and remove clears driver data before freeing the structure.
