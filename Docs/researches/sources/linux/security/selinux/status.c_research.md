# Research: sources/linux/security/selinux/status.c

## Purpose

`status.c` maintains the mmap-visible SELinux kernel status page used by userspace to observe enforcing-mode and policy-load changes without a syscall on every access-control check.

## Important APIs/Data Structures

- `selinux_kernel_status_page()` lazily allocates and initializes the status page.
- `selinux_status_update_setenforce()` updates the enforcing flag.
- `selinux_status_update_policyload()` updates the policy-load sequence and deny-unknown flag.
- The page begins with `struct selinux_kernel_status`, including version, sequence, enforcing, policyload, and deny_unknown fields.

## Control Flow

The status page is allocated under `selinux_state.status_lock` and initialized with the current enforcing state and unknown-class policy. Updates use a seqlock-like pattern: increment `sequence` to an odd value, issue a write barrier, update fields, issue another write barrier, and increment `sequence` again so userspace can detect consistent snapshots.

## Dependencies

The file depends on SELinux global state and security helpers from `security.h`, AVC-facing declarations from `avc.h`, page allocation and address helpers, mutexes, and memory barriers.

## Integration Points

`selinuxfs` exposes the page through `/selinux/status`. `services.c` calls `selinux_status_update_policyload()` after policy commits, and enforcing-mode control paths call `selinux_status_update_setenforce()`. Userspace AVC implementations can mmap and poll the sequence field.

## Risks

Userspace relies on the seqlock protocol; missing barriers or sequence increments could expose torn updates. Lazy allocation must be serialized so only one page is installed. `deny_unknown` must track `security_get_allow_unknown()` after policy changes to keep userspace cache behavior consistent.

## Test/Build Signals

Runtime signals include successful mmap of the SELinux status file, version and initial fields populated, sequence becoming even after updates, enforcing toggles reflected in the page, and policy-load sequence/deny_unknown updates after policy reload.
