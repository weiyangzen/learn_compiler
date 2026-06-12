# Research: sources/linux/arch/powerpc/kvm/fpu.S

## Purpose
Provides assembly helper entry points that let kernel KVM code execute PowerPC floating-point instructions on behalf of guests while explicitly loading and saving FPSCR, CR, and result buffers.

## Important APIs/Data Structures
The file is macro-driven. `FPS_ONE_IN/TWO_IN/THREE_IN` generate single-precision helpers like `fps_fres`, `fps_fadds`, and `fps_fmadds`. `FPD_NONE_IN/ONE_IN/TWO_IN/TWO_IN_CR/THREE_IN` generate double-precision helpers like `fpd_fsqrt`, `fpd_fcmpu`, and `fpd_fmadd`. `fpd_load_*` and `fpd_return` are shared prologue/epilogue routines. `kvm_cvt_fd` and `kvm_cvt_df` provide simple float/double conversions.

## Control Flow
Each generated helper loads caller-supplied FPSCR state, loads one to three operands from memory into FPRs, executes the specific FP instruction, stores the result, captures the updated FPSCR with `mffs`, and for compare-style helpers also preserves CR updates. The shared double-precision loaders reduce repetition by staging operands and machine state before branching back to the actual instruction body.

## Dependencies
Depends on PowerPC assembly support headers like `ppc_asm.h`, `asm-offsets.h`, and register/page definitions. The file assumes callers have already arranged legal kernel FP usage context.

## Integration Points
These helpers are a low-level service layer for higher KVM emulation code that needs architecturally correct FP behavior without reimplementing instruction semantics in C. The naming and calling convention indicate they are consumed by C code elsewhere in the PowerPC KVM stack rather than being standalone runtime entry points.

## Risks
Because the helpers directly manipulate FPR0-FPR3, FPSCR, and CR, misuse outside a properly prepared FP context would corrupt host state. The interfaces are raw pointer-based and instruction-specific, so caller/callee convention mismatches would silently produce wrong guest results. There are also no internal guards around kernel FP enablement.

## Test/Build Signals
Build success depends on PowerPC assembler support for the emitted instructions and macros. There are no local tests in this file; validation is indirect through any guest FP emulation path that uses these helpers and checks both result values and FPSCR/CR side effects.
