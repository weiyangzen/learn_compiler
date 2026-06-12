# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_srv_stat.c

## Purpose
Implements the lockless DMUB status notification retrieval API for outbox1. It converts DMUB outbox commands into higher-level `struct dmub_notification` data.

## Important APIs/Data Structures
The only exported API is `dmub_srv_stat_get_notification(struct dmub_srv *dmub, struct dmub_notification *notify)`. It reads `union dmub_rb_out_cmd`, fills `struct dmub_notification`, and uses `dmub->outbox1_rb` plus hardware callbacks `get_outbox1_wptr` and `set_outbox1_rptr`.

## Control Flow
The function rejects uninitialized hardware with `DMUB_STATUS_INVALID` and no-data notification. Otherwise it refreshes outbox1 write pointer, attempts to read the front command, switches on outbox command type, copies type-specific payloads, pops the ring entry, writes the hardware read pointer, and reports whether more notifications remain.

## Dependencies
Includes `dmub/dmub_srv_stat.h` and `dmub/inc/dmub_cmd.h`. It relies on DMUB ring helpers, outbox command definitions, AUX/HPD/FUSED_IO payload structs, and generation-specific outbox pointer callbacks.

## Integration Points
Used by display status paths that must not take DAL/DC locks. Generation files explicitly comment that outbox1 WPTR/RPTR helpers are intended for this function. It bridges firmware outbox messages to driver notification handling.

## Risks
The function intentionally mutates only `outbox1_rb`, relying on exclusive access by this stat path. Unsupported command types are silently mapped to no data. If hardware pointers are stale or ring state is corrupt, notification ordering and pending reporting can be wrong.

## Test/Build Signals
Build verifies command union and notification field compatibility. Runtime signals include AUX reply handling, HPD/HPD IRQ reporting, set-config replies, DPIA notifications, HPD sense payload copies, FUSED_IO requests, and correct pending-notification behavior.
