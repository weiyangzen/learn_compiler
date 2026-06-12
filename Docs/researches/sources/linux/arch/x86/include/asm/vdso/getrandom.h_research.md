# Research: sources/linux/arch/x86/include/asm/vdso/getrandom.h

## Purpose
This header provides a minimal inline syscall wrapper that lets x86 vDSO code or closely related low-level code invoke `getrandom()` directly without depending on libc.

## Important APIs/data structures
- `getrandom_syscall(void *buffer, size_t len, unsigned int flags)` is the sole API. It issues the raw x86-64 `syscall` instruction with `__NR_getrandom`.
- The wrapper uses the standard x86-64 syscall register convention: `%rax` for the syscall number and return value, `%rdi/%rsi/%rdx` for the three arguments, with `%rcx` and `%r11` clobbered.

## Control flow
Control flow is straightforward: load the syscall number and arguments into fixed registers, execute `syscall`, collect the return value from `%rax`, and return it as `ssize_t`. Negative return values represent kernel errors in raw syscall form.

## Dependencies
- Includes `asm/unistd.h` for `__NR_getrandom`.
- Depends on C-visible `ssize_t` and `size_t` definitions being available from prior includes in the compilation unit.
- The wrapper is guarded out for assembler code.

## Integration points
- Low-level randomness paths can call this helper when they need a direct kernel fallback rather than a pure vDSO implementation.
- It fits the same pattern as the more general syscall helpers in neighboring vDSO headers, but is specialized for a single syscall.

## Risks
- The inline assembly is architecture-specific and assumes x86-64 syscall ABI; it is not a generic wrapper.
- It returns the raw kernel convention directly. Callers must handle negative error returns correctly instead of assuming `errno` translation.
- Any register-clobber mistake would corrupt calling code in subtle ways, but the declared clobbers match the x86-64 syscall contract.

## Test/build signals
- Build signal: the header compiles only when `__NR_getrandom` and the relevant scalar types are visible.
- Runtime signal: callers should observe the same success lengths and negative error codes as a direct `getrandom` system call.
