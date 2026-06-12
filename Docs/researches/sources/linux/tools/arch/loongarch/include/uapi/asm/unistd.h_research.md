# Research: sources/linux/tools/arch/loongarch/include/uapi/asm/unistd.h

## Purpose
- LoongArch syscall-selection header for tools, requesting clone support before including the generic syscall number table.

## Important APIs/Data Structures
- `__ARCH_WANT_SYS_CLONE` selects the generic clone syscall entry.
- The file includes `<asm-generic/unistd.h>` for the actual syscall numbers.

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
