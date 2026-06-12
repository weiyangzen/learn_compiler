# Research: sources/linux/kernel/regset.c

## Purpose
`regset.c` provides small common helpers for fetching architecture-defined user register sets from a target task and optionally copying them to user memory. It abstracts allocation and `struct membuf` handling around `struct user_regset::regset_get`.

## Important APIs/Data Structures
- `__regset_get()` is the internal worker that clamps requested size, optionally allocates a temporary buffer, calls `regset->regset_get()`, and returns bytes produced.
- `regset_get()` fills a caller-provided kernel buffer.
- `regset_get_alloc()` allocates a kernel buffer for the caller and stores it through `void **data`.
- `copy_regset_to_user()` fetches one regset from a `struct user_regset_view` and copies it to a user pointer.
- Key data structures are `struct user_regset`, `struct user_regset_view`, `struct task_struct`, and `struct membuf`.

## Control Flow
`__regset_get()` rejects regsets without `regset_get` using `-EOPNOTSUPP`, clamps `size` to `regset->n * regset->size`, and allocates zeroed memory with `kvzalloc()` when `*data` is NULL. It then calls the architecture regset getter with a `membuf` initialized to the buffer and remaining size. Negative getter results free only memory allocated by this call and propagate the error. Success stores the buffer pointer back and returns `size - res`, where `res` is the unused `membuf` space.

`regset_get()` passes a stack copy of the caller buffer pointer so `__regset_get()` cannot replace the caller's pointer. `regset_get_alloc()` forces allocation by setting `*data = NULL`. `copy_regset_to_user()` allocates, copies any positive byte count with `copy_to_user()`, translates copy failure to `-EFAULT`, and frees the temporary buffer.

## Dependencies
- Architecture-specific regset definitions and getter callbacks from `linux/regset.h`.
- Kernel allocation APIs `kvzalloc()` and `kvfree()`.
- User copy API `copy_to_user()` and standard error codes.
- Task inspection callers such as ptrace, core dump, or ELF note generation provide the target task and regset view.

## Integration Points
- Exported `regset_get()` and `regset_get_alloc()` are available to other kernel code needing register snapshots.
- `copy_regset_to_user()` is a convenience helper for ptrace-like user-facing paths.
- The file relies on each architecture's `regset_get` callback to honor `membuf.left` and populate registers in the view-defined layout.

## Risks
- `copy_regset_to_user()` accepts `offset` but does not use it directly; correctness depends on the selected regset getter and call contract in this source snapshot.
- Size arithmetic uses `regset->n * regset->size`; malformed regset metadata could overflow before clamping.
- Returning `size - res` assumes callbacks report remaining bytes consistently.
- Allocated buffers are freed only by callers of `regset_get_alloc()` after success; callers must own that lifecycle.
- User copy failure drops the fetched buffer and reports only `-EFAULT`, so partial-copy detail is not preserved.

## Test/Build Signals
- Architecture builds should cover regsets with and without `regset_get`.
- Ptrace/core-dump tests should verify byte counts, clamping to register-set size, allocation ownership, and user-copy failure handling.
- Fault-injection tests around `kvzalloc()` and `copy_to_user()` should return `-ENOMEM` and `-EFAULT` respectively.
- Static analysis should flag any mismatch between the unused `offset` parameter and expected API semantics.
