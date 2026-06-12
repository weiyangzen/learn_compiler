# Research: sources/linux/fs/eventpoll.c

## Purpose

This file implements Linux `epoll`: scalable readiness notification for pollable file descriptors. It owns eventpoll file creation, monitored item insertion/modification/removal, waitqueue callbacks, ready-list transfer to userspace, nested epoll loop prevention, optional busy-poll tuning, proc/sysctl exposure, and cleanup when either epoll files or watched files are released.

## Important APIs/Data Structures

- `struct eventpoll` is the epoll instance. It contains `mtx`, waitqueues for `epoll_wait()` and epoll-file polling, the ready list, spinlock, RB tree of monitored items, overflow list, owner user, self file, refcount, reverse refs, and optional busy-poll settings.
- `struct epitem` represents one monitored file descriptor and stores its RB node, ready-list link, target `file`/fd key, poll waitqueue hooks, owning eventpoll, file reverse-link, optional wakeup source, and requested `epoll_event`.
- `struct eppoll_entry` is the waitqueue entry installed into target file waitqueues and points back to its `epitem`.
- `eventpoll_fops` implements release, poll, ioctl, compat ioctl, llseek, and optional fdinfo display for epoll anonymous files.
- `do_epoll_ctl()`, `epoll_sendevents()`, and `do_epoll_wait()` are the main kernel entry points behind the syscalls and in-kernel send-events path.
- Slab caches `epi_cache`, `pwq_cache`, and `ephead_cache` allocate monitored items, waitqueue hooks, and reverse-reference heads.

## Control Flow

- `eventpoll_init()` computes `max_user_watches`, creates slab caches, registers `/proc/sys/fs/epoll/max_user_watches`, and runs at `fs_initcall`.
- `epoll_create1()` and legacy `epoll_create()` call `do_epoll_create()`, allocate `struct eventpoll`, wrap it in an anonymous inode file, and publish the fd.
- `epoll_ctl()` copies the user event for operations that need it, then `do_epoll_ctl()` validates fds, poll capability, EPOLLWAKEUP permissions, EPOLLEXCLUSIVE constraints, and nested epoll rules.
- `EPOLL_CTL_ADD` can take `epnested_mutex`, runs loop/path checks for nested epoll, allocates an `epitem`, attaches reverse refs to the target file, inserts into the RB tree, installs poll callbacks, and queues the item immediately if already ready.
- Target file wakeups call `ep_poll_callback()`, which filters event masks, appends the item to `rdllist` or `ovflist`, handles wakeup sources, wakes `epoll_wait()` sleepers, and wakes pollers of the epoll fd.
- `ep_poll()` implements `epoll_wait` looping: it tries to send available events, optionally busy-polls, handles signals and timeouts, adds an exclusive autoremove wait entry, and rechecks readiness under `ep->lock`.
- `ep_send_events()` steals the ready list with `ep_start_scan()`, polls each item, copies events to userspace, applies oneshot/edge/level-trigger behavior, then merges overflow events back through `ep_done_scan()`.
- Release paths use `ep_clear_and_put()` for epoll file close and `eventpoll_release_file()` for watched file close, unregistering poll callbacks and freeing epitems under the correct locks.

## Dependencies

- VFS file, anonymous inode, fd, poll, waitqueue, rbtree, RCU hlist, refcount, slab, sysctl, proc fdinfo, compat syscall, uaccess, wakeup-source, user accounting, and mutex/spinlock APIs.
- Optional network busy-poll support uses NAPI helpers and `EPIOCSPARAMS`/`EPIOCGPARAMS` ioctls.
- Signal mask helpers support `epoll_pwait` and `epoll_pwait2`, including compat variants.

## Integration Points

- Userspace integrates through `epoll_create`, `epoll_create1`, `epoll_ctl`, `epoll_wait`, `epoll_pwait`, and `epoll_pwait2`.
- Any file implementing `.poll` can be watched; epoll installs `ep_poll_callback()` into that file's waitqueues.
- Epoll files themselves are pollable, enabling nested epoll with explicit cycle and depth controls.
- File teardown calls `eventpoll_release_file()` so closing a watched fd automatically removes it from all epoll sets.
- `/proc/<pid>/fdinfo/<epfd>` lists watched target fds and event masks, while sysctl limits per-user watch memory.

## Risks

- Lock ordering is central: `epnested_mutex`, then `ep->mtx`, then `ep->lock`. Violating this order can deadlock, especially with nested epoll.
- Ready events that arrive during userspace copy go to `ovflist`; mishandling the transition between `rdllist`, `txlist`, and `ovflist` can lose events or duplicate wakeups.
- Nested epoll loop and reverse-path checks prevent cycles and wakeup storms. Skipping full checks for complex topologies can make wakeups unbounded.
- `POLLFREE` handling must coordinate with waitqueue removal using release/acquire ordering; otherwise epoll can remove a wait entry after the target queue is gone.
- `EPOLLONESHOT`, `EPOLLET`, and `EPOLLEXCLUSIVE` have distinct requeue/wakeup behavior, so modifications must preserve user-visible semantics.
- File lifetime is subtle because files are SLAB_TYPESAFE_BY_RCU; `epi_fget()` relies on epoll mutex exclusion with file release.

## Test/Build Signals

- Build signal: compile with procfs, sysctl, compat, debug lock allocation, PM sleep, and NET_RX_BUSY_POLL feature combinations.
- Functional tests should cover add/mod/del, duplicate add, close watched fd, close epoll fd, level-trigger, edge-trigger, oneshot, exclusive wakeups, nested epoll, invalid self-add, and timeout/signal behavior.
- Stress tests should exercise concurrent `epoll_ctl`, target wakeups, `epoll_wait`, fd close, and nested epoll creation.
- Observability signals include `/proc/sys/fs/epoll/max_user_watches`, fdinfo `tfd` lines, and ioctl get/set of busy-poll parameters where enabled.
