# Research: sources/libunwind/src/ia64/longjmp.S

## Purpose
- This assembly file provides the continuation label used by IA-64 longjmp-style helpers once unwind-based state restoration has completed.
- It is a minimal handoff shim rather than a full setjmp/longjmp implementation by itself.

## Important APIs/Data Structures
- The key exported symbol is `_UI_longjmp_cont` inside the `longjmp_continuation` procedure.
- The contract is simple: `r15` carries the return branch target and `r16` carries the longjmp return value that must appear in `r8`.

## Control Flow
- The procedure restores `rp` from `r15`, copies the desired return value from `r16` into `r8`, and branches to the restored return pointer.
- There is no other branching or state management in this file; all nontrivial restoration work happens before control reaches this continuation.

## Dependencies
- The file depends on IA-64 calling conventions and on C helpers elsewhere in libunwind arranging `r15` and `r16` according to this continuation contract.
- It also depends on the usual platform assembly conventions for symbol export and executable-stack suppression.

## Integration Points
- Higher-level longjmp or siglongjmp support uses this continuation as the final return site after reconstructing the target frame.
- Because it contains only the final branch, it integrates tightly with the unwind-driven context restoration path rather than acting as a standalone control-transfer primitive.

## Risks
- The file is tiny, but any calling-convention mismatch in how preceding code populates `r15` or `r16` would produce an immediate wrong-branch or wrong-return-value failure.
- Its simplicity also means debugging failures usually requires inspecting the caller, not this continuation itself.

## Test/Build Signals
- The build signal is successful assembly and export of `_UI_longjmp_cont`.
- A runtime signal is a correct nonlocal return value and branch target when the surrounding longjmp machinery invokes the continuation.
