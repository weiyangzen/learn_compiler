# Research: sources/linux/include/linux/eventpoll.h

## Purpose
Declares internal epoll helpers for releasing file references, sending ready events, controlling epoll sets, and writing events to userspace.

## Important APIs/Data Structures
Key APIs include `eventpoll_release_file()`, `eventpoll_release()`, `epoll_sendevents()`, `do_epoll_ctl()`, `ep_op_has_event()`, and `epoll_put_uevent()`. `get_epoll_tfile_raw_ptr()` is available for KCMP support.

## Control Flow
On file final put, `eventpoll_release()` checks `file->f_ep` and calls the slow unlink path only when the file was attached to epoll. `epoll_sendevents()` copies ready events to userspace. `do_epoll_ctl()` handles add/modify/delete, and `ep_op_has_event()` determines whether userspace event data is required.

## Dependencies
Includes UAPI eventpoll and KCMP headers. Uses `struct file`, user-copy helpers, and optional ARM OABI compatibility.

## Integration Points
Integrated with VFS file lifecycle, epoll syscalls, KCMP comparisons, and architecture-specific userspace event layout handling.

## Risks
`file->f_ep` fast-path assumptions rely on file lifetime and locking rules documented in the comment. User-copy failure in `epoll_put_uevent()` returns `NULL`. ARM OABI has a special layout.

## Test/Build Signals
Signals include epoll add/mod/del/wait tests, closing watched files, KCMP epoll tests, ARM OABI builds, and !`CONFIG_EPOLL` builds.
