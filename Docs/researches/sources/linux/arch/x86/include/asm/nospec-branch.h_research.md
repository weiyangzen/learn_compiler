# Research: sources/linux/arch/x86/include/asm/nospec-branch.h

## Purpose
Defines the bulk of x86's branch-speculation mitigation contract: retpoline and return-thunk declarations, call-depth tracking, RSB stuffing, IBPB/SPEC_CTRL helpers, VERW-based buffer clearing, and the assembly/C glue that low-level entry code and some C code use.

## Important APIs/Data Structures
- `RET_DEPTH_*`, `CREDIT_CALL_DEPTH`, `RESET_CALL_DEPTH*`, and `INCREMENT_CALL_DEPTH` define the call-depth-tracking model used on some Intel CPUs.
- Macros such as `__FILL_RETURN_BUFFER`, `__FILL_ONE_RETURN`, `UNTRAIN_RET`, `CLEAR_CPU_BUFFERS`, `CLEAR_BRANCH_HISTORY`, `CALL_NOSPEC`, and `THUNK_TARGET()` define the core mitigation instruction sequences.
- The file declares return-thunk and retpoline symbols like `__x86_return_thunk()`, `retbleed_return_thunk()`, `srso_return_thunk()`, and the per-register indirect thunk arrays.
- C helpers such as `alternative_msr_write()`, `indirect_branch_prediction_barrier()`, `firmware_restrict_branch_speculation_start()/end()`, `update_spec_ctrl_cond()`, `spec_ctrl_current()`, `x86_clear_cpu_buffers()`, and `x86_idle_clear_cpu_buffers()` expose mitigation control to higher-level code.
- `enum spectre_v2_mitigation`, `enum spectre_v2_user_mitigation`, and `enum ssb_mitigation` categorize the major mitigation modes.

## Control Flow
- A large portion of the header is assembly-only and relies on the alternatives framework to patch in the right mitigation sequence for the active CPU and build configuration.
- Return-stack-buffer management is explicit: the file provides both full RSB stuffing and one-return fill helpers, then combines them with call-depth accounting and RET untraining macros.
- The C side uses per-CPU state and MSR writes to manage SPEC_CTRL/IBPB transitions for firmware calls, user transitions, and idle-buffer clearing.
- When mitigation configs are absent, many declarations reduce to stubs or empty macros so code can compile without paying runtime cost.

## Dependencies
- Depends on static keys, objtool annotations, linkage helpers, alternatives, CPU feature bits, `msr-index.h`, unwind hints, per-CPU declarations, and segment helpers.
- Several consumers, including Hyper-V and MWAIT idle code, include this header specifically for `CALL_NOSPEC` or CPU-buffer-clearing helpers.

## Integration Points
- Used directly by x86 entry/exit assembly, indirect-call sites, firmware-call wrappers, Hyper-V hypercall code, and idle code.
- Acts as the shared mitigation vocabulary for retpoline, eIBRS/IBRS, SRSO, RETBleed, PBRSB, BHI, and transient data-sampling countermeasures.

## Risks
- This is one of the most fragile x86 headers in the tree. It encodes CPU-vendor-specific security workarounds in inline assembly and alternatives patching; small mistakes can re-open vulnerabilities or break boot.
- Many helpers assume precise ordering around CR3 switches, return instructions, or SPEC_CTRL writes. Using a macro in the wrong context can be actively unsafe.
- Because the file serves both assembly and C consumers, symbol declarations, annotations, and stringified instruction forms must all stay aligned.

## Test/Build Signals
- Key build signals include `CONFIG_MITIGATION_RETPOLINE`, `CONFIG_MITIGATION_RETHUNK`, `CONFIG_MITIGATION_UNRET_ENTRY`, `CONFIG_MITIGATION_SRSO`, `CONFIG_MITIGATION_CALL_DEPTH_TRACKING`, `CONFIG_MITIGATION_ITS`, and `CONFIG_X86_64`.
- Static keys like `switch_mm_cond_ibpb`, per-CPU `x86_spec_ctrl_current`, and the exported thunk symbols show this contract is exercised in both hot paths and boot-time patching.
