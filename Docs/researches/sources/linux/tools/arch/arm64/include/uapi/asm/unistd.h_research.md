# Research: sources/linux/tools/arch/arm64/include/uapi/asm/unistd.h

## Purpose
- arm64 syscall-selection header for tools, enabling arm64-specific generic syscall wants before including the generic syscall number table.

## Important APIs/Data Structures
- `__ARCH_WANT_RENAMEAT`, `__ARCH_WANT_NEW_STAT`, `__ARCH_WANT_SET_GET_RLIMIT`, `__ARCH_WANT_TIME32_SYSCALLS`, and `__ARCH_WANT_MEMFD_SECRET` select generic syscall definitions.
- The file includes `<asm-generic/unistd.h>` after declaring those wants.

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
