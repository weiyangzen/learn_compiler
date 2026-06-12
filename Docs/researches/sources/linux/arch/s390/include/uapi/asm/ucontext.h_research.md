# Research: sources/linux/arch/s390/include/uapi/asm/ucontext.h

## Purpose
This header defines the s390 `ucontext` layouts used by real-time signal frames, including an extensible variant that can carry high GPRs and vector-register state.

## Important APIs/data structures
The key flags are `UC_GPRS_HIGH` and `UC_VXRS`, which describe valid content in the extended machine-context area. The main structures are `struct ucontext` and `struct ucontext_extended`. Both carry `uc_flags`, `uc_link`, `uc_stack`, `_sigregs uc_mcontext`, and `uc_sigmask`; the extended form appends `_sigregs_ext uc_mcontext_ext`.

## Control flow
Signal delivery or context-capture code writes one of these layouts onto a user-visible frame. Consumers inspect `uc_flags` to know whether the appended extended context is valid, then restore or analyze the register state accordingly.

## Dependencies
This header depends on the signal ABI types already defined through `stack_t`, `sigset_t`, `_sigregs`, and `_sigregs_ext`, so it is tightly coupled to `signal.h` and `sigcontext.h`.

## Integration points
It integrates with `rt_sigreturn`, libc context-management functions, unwinders, checkpoint/restart logic, and debuggers that need to parse or synthesize s390 signal contexts.

## Risks
The comments explicitly state that `struct ucontext_extended` is not fixed-size and may grow when new register state is added. Consumers therefore must honor `uc_flags` and avoid hard-coding assumptions beyond the documented prefix. The `__unused` padding also exists specifically to absorb larger libc `sigset_t` expectations.

## Test/build signals
There are no tests in the file. Correctness is visible indirectly through working real-time signal delivery/return and stable context parsing in libc and debugging tools.
