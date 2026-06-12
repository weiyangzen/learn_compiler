# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/dmub_srv_stat.h

## Purpose

This header declares the lock-constrained DMUB service statistics/notification interface. It exists for notification retrieval paths that are called without acquiring DAL and DC locks and therefore must only touch state explicitly reserved for those paths.

## Important APIs/Data Structures

- `dmub_srv_stat_get_notification(struct dmub_srv *dmub, struct dmub_notification *notify)` retrieves a DMUB outbox notification into a caller-provided notification structure.
- The API uses `struct dmub_srv` and `struct dmub_notification` from `dmub_srv.h`.
- The relevant service state is documented in `struct dmub_srv`: `outbox1_rb` is accessed without DAL and DC locks and is intended only for this notification API.

## Control Flow

- This header contains no implementation.
- Callers include the header and call `dmub_srv_stat_get_notification()` from contexts that do not hold the usual display locks.
- The implementation is expected to inspect the dedicated outbox notification state and fill `struct dmub_notification`, returning a `dmub_status`.

## Dependencies

- Includes `dmub_srv.h` for service state, notification type definitions, and `enum dmub_status`.
- Depends on the DMUB ring-buffer and notification protocol types brought in transitively by `dmub_srv.h` and `inc/dmub_cmd.h`.

## Integration Points

- Integrates with DMUB outbox notification handling for AUX replies, HPD events, set-config replies, DPIA notifications, HPD sense notifications, fused IO, and related notification types declared in `dmub_srv.h`.
- Provides a narrow API for stat/notification consumers that cannot acquire the normal DAL/DC locks.
- The lockless access contract ties directly to `dmub_srv.outbox1_rb`.

## Risks

- The header comment explicitly warns that these interfaces are called without DAL and DC locks. Implementations must not access unrelated mutable `dmub_srv` fields.
- Notification consumers must handle `DMUB_NOTIFICATION_NO_DATA` or status failures without assuming a notification was filled.
- Because synchronization is intentionally limited, any expansion of this interface needs careful review for races with normal DMUB service operations.

## Test/Build Signals

- Build signal: this header should compile anywhere `dmub_srv.h` is valid.
- Concurrency signal: tests or review should verify the implementation only touches variables reserved for lockless stat access.
- Behavioral signal: notification retrieval should be tested for no-data, single notification, and pending-notification cases.
- Integration signal: HPD/AUX/DPIA notification users should verify they can call this API from their intended lock context.
