# Research: sources/linux/drivers/android/binder/deferred_close.rs

## Purpose

This file implements deferred file-descriptor closing for the Rust Binder path. Its job is to remove an fd immediately from the current task’s fd table while postponing the final `fput` until task-work execution on the return-to-userspace path, avoiding Binder-specific races with `fdget` users.

## Important APIs/Data Structures

- `DeferredFdCloser` is the public helper. It owns a `KBox<DeferredFdCloserInner>`.
- `DeferredFdCloserInner` is `#[repr(C)]` and stores `twork: MaybeUninit<bindings::callback_head>` plus `file: *mut bindings::file`.
- `DeferredFdCloseError` has two semantic failure modes: `TaskWorkUnavailable` and `BadFd`, and converts to `ESRCH` or `EBADF`.
- Key methods are `DeferredFdCloser::new`, `close_fd`, and the task-work callback `do_close_fd`.

## Control Flow

- `new()` allocates a boxed inner object with a null file pointer, which is the base invariant for safe construction.
- `close_fd()` first rejects kernel-thread callers because task work cannot run there.
- It then converts the boxed inner object to a raw pointer, initializes the task-work callback, and enqueues it with `task_work_add(TWA_RESUME)`. This step happens before attempting the fd close because task-work scheduling can fail.
- After successful scheduling, it calls `file_close_fd(fd)` to detach the fd from the table, takes an additional file ref with `get_file`, performs `filp_close`, and stores the retained file pointer into the task-work object.
- When the current task resumes toward userspace, `do_close_fd()` reconstructs the `KBox`, calls `fput` if a file pointer was stored, and then lets the allocation drop.

## Dependencies

- Kernel Rust allocation types and raw C bindings, especially `task_work_add`, `init_task_work`, `file_close_fd`, `filp_close`, and `fput`.
- Current-task inspection through `kernel::current!()` and `PF_KTHREAD`.
- Binder transaction cleanup code that needs safe close-on-free behavior.

## Integration Points

- `allocation.rs` uses this helper when dropping allocations that carry close-on-free fd metadata for the current process leader.
- Any Binder Rust path that must close an fd without violating `fdget`/light-ref lifetime assumptions can reuse this helper.
- Error conversion into plain `Error` lets Binder cleanup paths integrate it into existing errno-based flows when necessary.

## Risks

- The raw-pointer handoff is delicate. Once `KBox::into_raw` is called, the callback path becomes responsible for eventually reconstructing and dropping the box.
- Scheduling task work before closing the fd is intentional. Reordering those steps would reopen the original race this helper exists to prevent.
- The method assumes the callback runs before any surviving light refs become unsafe; that assumption is tied to the kernel’s return-to-userspace semantics.
- `BadFd` leaves the already-scheduled task work in place and relies on the callback to notice the null file pointer and self-clean, so consumers should not assume synchronous rollback.

## Test/Build Signals

- Build signal: this file is tightly coupled to kernel task-work and file-binding APIs, so signature or binding drift should compile-break quickly.
- Behavioral signal: valid fds should disappear from the fd table immediately after `close_fd()` while the final ref drop occurs later on userspace return.
- Negative signal: calling from a kthread should fail with `TaskWorkUnavailable`, and invalid fds should fail with `BadFd`.
- Regression signal: any use-after-free or double-close around Binder fd cleanup likely implicates this deferred path.
