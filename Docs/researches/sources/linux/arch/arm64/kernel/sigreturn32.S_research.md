# Research: sources/linux/arch/arm64/kernel/sigreturn32.S

## Purpose
- Provides the raw AArch32 ARM and Thumb sigreturn/rt_sigreturn restorer instruction sequences embedded in read-only data for compat signal delivery.
- Supplies fallback return stubs when userspace does not provide `SA_RESTORER`.

## Important APIs/Data Structures
- `__aarch32_sigret_code_start` / `__aarch32_sigret_code_end`: exported bounds for the code blob.
- Encoded instruction pairs for:
- ARM `sigreturn`
- Thumb `sigreturn`
- ARM `rt_sigreturn`
- Thumb `rt_sigreturn`

## Control Flow
- There is no kernel control flow here; `signal32.c` computes offsets into this blob and points the compat handler’s LR at the correct sequence.
- Each sequence loads the compat syscall number into `r7` and executes `svc` with that syscall number.

## Dependencies
- Depends on compat syscall number definitions from `asm/unistd_compat_32.h`.
- Assumes the VDSO/sigpage mapping exposes this blob to compat userspace in the expected layout.

## Integration Points
- Used indirectly by `compat_setup_return()` in `signal32.c` to synthesize a restorer address for ARM or Thumb handlers.
- Forms part of the compat signal ABI exposed to 32-bit tasks on arm64.

## Risks
- The exact byte layout matters because callers index into the blob by small fixed offsets.
- Any mismatch between encoded instructions and compat syscall numbering would break all compat signal returns.

## Test/Build Signals
- Exercised whenever a compat task uses the kernel-provided signal restorer path.
- Build-time symbol export and read-only section placement are the main structural checks.

