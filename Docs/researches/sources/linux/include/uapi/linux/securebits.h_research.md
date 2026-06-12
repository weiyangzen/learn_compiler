# Research: sources/linux/include/uapi/linux/securebits.h

## Purpose
`securebits.h` defines per-thread securebits controlling Linux capability behavior across UID transitions and exec. It is used by privileged launchers, sandboxes, and service managers to lock down capability semantics.

## Important APIs/Data Structures
The header provides `issecure_mask()` and bit definitions for `SECURE_NOROOT`, `SECURE_NO_SETUID_FIXUP`, `SECURE_KEEP_CAPS`, `SECURE_NO_CAP_AMBIENT_RAISE`, `SECURE_EXEC_RESTRICT_FILE`, and `SECURE_EXEC_DENY_INTERACTIVE`, each with a corresponding locked bit. Aggregate masks include `SECURE_ALL_BITS`, `SECURE_ALL_LOCKS`, and `SECURE_ALL_UNPRIVILEGED`.

## Control Flow
Userspace sets securebits through prctl capability operations. The kernel consults the bits during credential changes, setuid transitions, ambient capability changes, and exec permission logic. Locked bits prevent later relaxation by the process or its descendants.

## Dependencies
The header is self-contained and depends on the capability and credential semantics implemented elsewhere in the kernel.

## Integration Points
Integration points include `prctl(PR_SET_SECUREBITS)`, capability-aware service managers, container runtimes, and security policy tests.

## Risks
The bits are security-critical and mostly irreversible once locked. Misconfiguration can either retain capabilities unexpectedly or drop privileges needed later. Userspace must understand inheritance across fork/exec and kernel support for newer exec restriction bits.

## Test/Build Signals
Signals include UAPI compile tests, prctl get/set round trips, locked-bit immutability tests, setuid transition tests, ambient capability denial tests, and exec restriction policy checks.

