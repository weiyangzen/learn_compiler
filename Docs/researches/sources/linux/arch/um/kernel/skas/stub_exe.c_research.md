# Research: sources/linux/arch/um/kernel/skas/stub_exe.c

## Purpose
- Builds the standalone traced stub executable that enters seccomp/ptrace-compatible mode before handing control to UML.

## Important APIs/Data Structures
- The file is mostly structural; its main data is section layout or object-list metadata rather than callable APIs.

## Control Flow
- `real_init()` performs minimal runtime setup in a no-libc binary, then installs seccomp state and prepares the traced stub process image.
- The file is compiled with hardening and auto-init disabled so the standalone binary stays self-contained and compatible with the low-level startup sequence.

## Dependencies
- Direct includes reference: `<sys/ptrace.h>`, `<sys/prctl.h>`, `<sys/fcntl.h>`, `<asm/unistd.h>`, `<sysdep/stub.h>`, `<stub-data.h>`, `<linux/filter.h>`, `<linux/seccomp.h>`, ....
- This file sits on the kernel-facing side of UML and depends on Linux core subsystems plus the host adapter APIs exposed through `os.h`/SKAS helpers.

## Integration Points
- Integrates with the SKAS userspace-helper path, where kernel-side UML code mirrors state into traced host processes.

## Risks
- Ptrace ABI assumptions are brittle across host architectures and kernel versions; a small register-layout mismatch can break startup or syscall handling.
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.
- Address-space synchronization bugs can leak stale mappings or turn host errors into guest memory corruption.

## Test/Build Signals
- The file is 230 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
