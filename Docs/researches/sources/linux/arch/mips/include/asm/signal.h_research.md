# Research: sources/linux/arch/mips/include/asm/signal.h

## Purpose
This header is the in-kernel MIPS signal-architecture glue on top of the UAPI signal definitions. It decides when signal handlers use `siginfo`, exposes architecture-specific signal features, and declares low-level save/restore helpers used by the signal path.

## Important APIs/Data Structures
The key API surface is the `sig_uses_siginfo(ka, abi)` macro, which differs between O32 and other kernel configurations. The file also exports `__ARCH_HAS_IRIX_SIGACTION`, includes `asm/sigcontext.h` and `asm/siginfo.h`, and declares `protected_save_fp_context`, `protected_restore_fp_context`, and `do_notify_resume`.

## Control Flow
The only embedded logic is the `sig_uses_siginfo` decision tree. Under `CONFIG_MIPS32_O32`, it treats non-O32 ABIs as always using `siginfo` and O32 as depending on `SA_SIGINFO`. Otherwise it uses `IS_ENABLED(CONFIG_64BIT)` and `IS_ENABLED(CONFIG_TRAD_SIGNALS)` to resolve whether the signal frame should always carry siginfo or only when requested. At runtime, consumers call the declared helpers to save/restore FP state and finish thread-flag driven resume work.

## Dependencies
The file depends on `<uapi/asm/signal.h>`, `<asm/sigcontext.h>`, and `<asm/siginfo.h>`, plus the existence of `struct mips_abi`, `struct pt_regs`, and `__user` annotations in the wider architecture headers. Its logic is also shaped by `CONFIG_MIPS32_O32`, `CONFIG_64BIT`, and `CONFIG_TRAD_SIGNALS`.

## Integration Points
Core signal-delivery code, syscall restart/resume paths, and FP context management all integrate through this header. The declarations and macros here are the architecture-specific bridge between generic kernel signal code and MIPS ABI details.

## Risks
The main risk is ABI drift in `sig_uses_siginfo`: a wrong condition changes the layout of delivered signal frames and can break userspace in subtle ways. The FP save/restore helpers are declared but not described here, so callers rely on their exact semantics elsewhere. The `__ARCH_HAS_IRIX_SIGACTION` define also preserves legacy behavior that must remain compatible with existing MIPS userspace.

## Test/Build Signals
Build signal: successful compilation of MIPS signal code across ABI and traditional-signal configuration combinations. Runtime signals are correct handler invocation, correct `siginfo` delivery policy, and successful FP state preservation across signal boundaries.
