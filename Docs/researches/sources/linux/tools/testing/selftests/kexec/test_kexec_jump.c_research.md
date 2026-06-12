# Research: sources/linux/tools/testing/selftests/kexec/test_kexec_jump.c

## Purpose

`test_kexec_jump.c` is a small x86_64 helper that loads a minimal in-process purgatory segment with `KEXEC_PRESERVE_CONTEXT` and performs two kexec jumps back to Linux, validating basic kexec jump mechanics.

## Important APIs and Data Structures

- Inline assembly defines `purgatory_start`, `purgatory_start_b`, and `purgatory_end`.
- `struct kexec_segment` describes the loaded segment at physical address `0x400000`.
- The program calls `syscall(__NR_kexec_load, ...)` with `KEXEC_PRESERVE_CONTEXT`.
- It triggers kexec via `syscall(__NR_reboot, ..., LINUX_REBOOT_CMD_KEXEC)` twice.

## Control Flow

The assembly purgatory executes `int3`, rewrites the return stack target to the alternate purgatory entry, and returns to Linux. `main()` loads that segment, reboots into kexec once, then reboots into kexec a second time, expecting both jumps to return to the process. Any syscall failure exits with status 1; success prints `Success`.

## Dependencies

It depends on x86_64 assembly mode, Linux kexec and reboot syscalls, root privileges supplied by the wrapper script, `CONFIG_KEXEC_JUMP`, and a kernel/platform that can preserve context and return from kexec jump.

## Integration Points

The kexec Makefile builds this helper only for 64-bit x86, and `test_kexec_jump.sh` performs policy checks before invoking it.

## Risks

The helper uses a fixed physical load address and architecture-specific assembly. Failures may crash or reboot the kernel rather than returning a clean error. Secure boot or IMA policy can make this unsafe/inapplicable, so the wrapper skips those configurations.

## Test and Build Signals

Build success is a compiled `test_kexec_jump` on x86_64. Runtime success is two successful kexec reboot syscalls returning and a zero exit status; syscall errors are printed with `perror()`.
