# Research: sources/linux/net/ipv4/inet_timewait_sock.c

## Purpose

`inet_timewait_sock.c` manages generic INET TIME_WAIT socket allocation, publication, timer scheduling, descheduling, bind-hash removal, freeing, and purging during network namespace teardown. It lets TCP replace a full socket in the established hash with a compact timewait socket while preserving enough tuple, bind, and protocol state for duplicate suppression and lookup.

## Important APIs/Data Structures

- Exported APIs include `inet_twsk_bind_unhash()`, `inet_twsk_put()`, and `inet_twsk_deschedule_put()`. Other key functions are `inet_twsk_alloc()`, `inet_twsk_hashdance_schedule()`, `__inet_twsk_schedule()`, and `inet_twsk_purge()`.
- `struct inet_timewait_sock` stores copied tuple fields, bound device, TOS, local/remote ports, family, reuse/reuseport flags, hash, IPv6-only marker, transparent/connect-bind flags, protocol owner, cookie, netns, PSP state, timer, bind bucket pointers, death row pointer, and refcount.
- `struct inet_timewait_death_row` supplies the shared hashinfo, global timewait refcount, and maximum bucket limit.

## Control Flow

- `inet_twsk_alloc()` enforces the max timewait bucket limit, allocates from the protocol timewait slab, copies identity and policy fields from the closing full socket, initializes the timer, sets refcount to zero until publication, pins the protocol module, and initializes PSP state.
- `inet_twsk_hashdance_schedule()` attaches the timewait socket to the same bind and bind2 buckets as the full socket, sets the refcount to three for bind hash, ehash, and timer references, publishes it by replacing the full socket in the ehash nulls list, decrements protocol in-use count for the full socket, and arms the timer.
- `tw_timer_handler()` calls `inet_twsk_kill()`, which removes the timewait socket from ehash and bind hashes, drops the death-row count, and puts the socket.
- `inet_twsk_deschedule_put()` handles early kill. It first synchronizes with hashdance through the ehash lock, then shuts down the timer and kills the socket if the timer was active, finally consuming the caller's reference.
- `__inet_twsk_schedule()` arms or rearms the timer and updates timewait statistics. Fresh schedule increments the death-row timewait count.
- `inet_twsk_purge()` walks all ehash buckets, finds TIME_WAIT and NEW_SYN_RECV sockets belonging to dead netns, safely takes a refcount under RCU, and either deschedules timewait sockets or drops request sockets.

## Dependencies

- Depends on `inet_hashtables.c` for ehash lock lookup, bind hash functions, bind bucket destruction, and generic socket put handling.
- Depends on TCP for `tcp_twsk_destructor()`, timewait uniqueness/reuse decisions elsewhere, and request queue drop helpers for purge.
- Uses timers, RCU/nulls hash walking, local BH disabling, module owner references, protocol timewait slabs, and per-net namespace lifetime checks.

## Integration Points

- TCP close paths allocate a timewait socket, then call `inet_twsk_hashdance_schedule()` to replace the full socket.
- Connect-time hashing in `inet_hashtables.c` can recycle a timewait socket and then calls `inet_twsk_bind_unhash()`/`inet_twsk_deschedule_put()`.
- Netns cleanup calls `inet_twsk_purge()` to remove non-full sockets from dead namespaces.
- `sock_gen_put()` dispatches TIME_WAIT socket final put to `inet_twsk_free()`.

## Risks

- Publication order is critical: the refcount is initialized and memory-barriered before ehash replacement so RCU readers cannot see a zero-refcount published object.
- `inet_twsk_deschedule_put()` documents a timer shutdown race with hashdance; removing the ehash-lock synchronization can leak the timer reference.
- Bind bucket pointers are shared with the full socket until hashdance; bind unhash must be called under the appropriate bind locks.
- Timewait allocation limit uses the death-row count and can drop into no-timewait behavior under pressure.

## Test/Build Signals

- Runtime validation should cover high-rate TCP close/open cycles, timewait bucket limit pressure, timewait recycling on reconnect, netns teardown with timewait and SYN_RECV entries, and early deschedule paths.
- Build coverage needs TCP and INET timewait support; PSP hooks are also touched through `psp_twsk_init()`.
- Observable signals include `LINUX_MIB_TIMEWAITED`, `LINUX_MIB_TIMEWAITKILLED`, `LINUX_MIB_TIMEWAITRECYCLED`, stable bind bucket cleanup, and absence of timer/refcount lockdep or KASAN reports.
