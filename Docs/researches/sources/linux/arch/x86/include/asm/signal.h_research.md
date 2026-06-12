# Research: sources/linux/arch/x86/include/asm/signal.h

## Purpose
Provides a declaration-heavy architecture header for signal frame and context ABI. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `pt_regs`
- Functions/helpers surfaced here: `__gen_sigaddset`, `__const_sigaddset`, `__gen_sigdelset`, `__const_sigdelset`, `__const_sigismember`, `__gen_sigismember`
- Notable macros/constants: `_ASM_X86_SIGNAL_H`, `_NSIG`, `_NSIG_BPW`, `_NSIG_WORDS`, `SA_IA32_ABI`, `SA_X32_ABI`, `__ARCH_HAS_SA_RESTORER`, `__HAVE_ARCH_SIG_BITOPS`, `sigaddset`, `sigdelset`, `sigismember`

## Control Flow
Inline helpers like `__gen_sigaddset`, `__const_sigaddset`, `__gen_sigdelset`, `__const_sigdelset`, `__const_sigismember` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_SIGNAL_H`, `_NSIG`, `_NSIG_BPW`, `_NSIG_WORDS` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/linkage.h`, `uapi/asm/signal.h`, `asm/asm.h`, `uapi/asm/sigcontext.h`
- Data/type definitions referenced directly: `pt_regs`

## Integration Points
- Bridges kernel-internal code with a user-visible or virtualization ABI via included `uapi` definitions.
- Its type layouts are consumed across subsystem boundaries; notable structures include `pt_regs`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- This header carries many compile-time knobs, so small macro edits can produce broad behavioral changes without a single obvious call site.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere signal.h is included.
- ABI signal: compat, virtualization, or userspace-facing build/tests should still match the declared layouts and constants.
