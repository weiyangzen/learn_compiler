# Research: sources/linux/tools/arch/hexagon/include/uapi/asm/unistd.h

## Purpose
- Hexagon syscall-selection header for tools, declaring legacy syscall wants and mapping `sys_mmap2` to `sys_mmap_pgoff` before including generic syscall numbers.

## Important APIs/Data Structures
- `sys_mmap2` is aliased to `sys_mmap_pgoff`.
- `__ARCH_WANT_RENAMEAT`, `STAT64`, `SET_GET_RLIMIT`, `SYS_EXECVE`, `SYS_CLONE`, `SYS_VFORK`, `SYS_FORK`, and `TIME32_SYSCALLS` select generic syscall entries.
- The file includes `<asm-generic/unistd.h>` after those selections.

## Control Flow
- No runtime control flow exists; preprocessor feature macros are set before delegating to `asm-generic/unistd.h`.
- The generic header conditionally emits syscall numbers and prototypes according to the architecture wants.

## Dependencies
- Depends on `<asm-generic/unistd.h>` and the generic syscall table machinery.
- Architecture wants must match the kernel UAPI for the target architecture.

## Integration Points
- Used by Linux tools that need syscall numbers while building outside the target kernel tree.
- Connects architecture-specific syscall policy to the generic syscall numbering header.

## Risks
- Because this mirrors architecture ABI or kernel-side definitions for tools, local edits can silently desynchronize perf, KVM, or utility builds from the kernel contract.
- Missing or extra `__ARCH_WANT_*` definitions can expose the wrong syscall numbers to tools.
- Architecture-specific syscall offsets must remain stable because they are ABI.

## Test/Build Signals
- Build signal is successful preprocessing or compilation of a tool that includes this header; there is no standalone unit test in the file itself.
- A practical validation is that syscall-name/number consumers agree with the target kernel UAPI.
