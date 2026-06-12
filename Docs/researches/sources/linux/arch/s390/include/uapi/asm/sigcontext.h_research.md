# Research: sources/linux/arch/s390/include/uapi/asm/sigcontext.h

## Purpose
Defines the low-level register-save layouts embedded in s390 signal frames.

## Important APIs/data structures
`_psw_t`, `_s390_regs_common`, `_s390_fp_regs`, `_sigregs`, `_sigregs_ext`, and `struct sigcontext` are the key types. They capture PSW state, GPRs, ACRs, FPRs, and vector register halves. The constants such as `__NUM_GPRS`, `__NUM_VXRS_HIGH`, `_SIGMASK_COPY_SIZE`, and `__SIGNAL_FRAMESIZE` describe array sizes and frame expectations.

## Control flow
The header is declarative, but it defines how signal delivery and signal return move state between kernel and user stacks. `struct sigcontext` points at the saved register block and carries the old blocked-signal mask.

## Dependencies
Depends on `linux/compiler.h` and `linux/types.h`. It also relies on `__vector128` being available through the s390 type layer.

## Integration points
Used by signal handling code, libc signal trampolines, crash analysis tools, and any debugger inspecting saved signal frames on s390.

## Risks
Signal-frame layout is extremely ABI-sensitive. The split vector-register storage scheme and padding rules must remain stable for old userland to decode frames correctly.

## Test/build signals
Build signal is compatibility with signal/ucontext headers and libc consumers. Runtime signal is correct signal delivery/return, especially when floating-point and vector state is active.
