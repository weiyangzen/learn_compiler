# Research: sources/linux/arch/x86/kernel/tls.c

## Purpose
Implements x86 thread-local storage descriptor management for the GDT-backed TLS slots used by `set_thread_area`, `get_thread_area`, and ptrace regset access.

## Important APIs and Data Structures
- `do_set_thread_area()` and `do_get_thread_area()` are the core internal helpers.
- `SYSCALL_DEFINE1(set_thread_area)` and `SYSCALL_DEFINE1(get_thread_area)` expose the user ABI.
- `tls_desc_okay()` validates requested `struct user_desc` contents.
- `set_tls_desc()` writes one or more TLS descriptors into `thread.tls_array`.
- `regset_tls_active/get/set()` integrate TLS with the regset ptrace interface.

## Control Flow
Setting TLS first copies in a `user_desc`, validates that it is a safe 32-bit data segment or an empty descriptor, allocates a free slot if permitted, writes the descriptor into the task's TLS array while pinned to a CPU, and reloads matching segment registers when the modified task is current. Getting TLS translates the internal descriptor back into a `user_desc` and copies it out. The regset helpers expose the same descriptor array to ptrace/core-dump style interfaces and can batch-update multiple entries after validation.

## Dependencies
Depends on x86 descriptor helpers (`fill_ldt`, `get_desc_base`, `get_desc_limit`), per-task `thread_struct` TLS storage, segment-load helpers, and regset infrastructure.

## Integration Points
Used by 32-bit compatibility ABIs, thread libraries that still rely on GDT TLS entries, and ptrace/regset code. The companion header `tls.h` exports the regset callbacks.

## Risks
TLS descriptors are an old segmentation-based ABI with security-sensitive edge cases. The validation logic deliberately rejects 16-bit and non-present descriptors to avoid hard-to-sandbox behavior. Reload ordering for current vs. non-current tasks matters because descriptor contents and cached FS/GS base state can diverge.

## Test/Build Signals
Signals include successful thread library TLS setup in compat modes, correct ptrace visibility of TLS entries, and rejection of malformed descriptors. Build/runtime behavior varies by `CONFIG_X86_64` and whether 32-bit segmentation ABIs are exercised.
