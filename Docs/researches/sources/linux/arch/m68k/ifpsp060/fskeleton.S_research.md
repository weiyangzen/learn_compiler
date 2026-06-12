# Research: sources/linux/arch/m68k/ifpsp060/fskeleton.S

## Purpose
Provides sample operating-system call-outs and entry stubs for the Motorola 68060 Floating-Point Software Package (FPSP). It is an integration scaffold showing where Linux or another OS should attach real handlers.

## Important APIs/Data Structures
- Exported real-handler stubs: `_060_real_ovfl`, `_060_real_unfl`, `_060_real_operr`, `_060_real_snan`, `_060_real_dz`, `_060_real_inex`, `_060_real_bsun`, `_060_real_fline`, `_060_real_fpu_disabled`, `_060_real_trap`, `_060_fpsp_done`.
- Exported package entry stubs: `_060_fpsp_snan`, `_060_fpsp_operr`, `_060_fpsp_ovfl`, `_060_fpsp_unfl`, `_060_fpsp_dz`, `_060_fpsp_inex`, `_060_fpsp_fline`, `_060_fpsp_unsupp`, `_060_fpsp_effadd`.
- Call-out table base: `_FP_CALL_TOP`.

## Control Flow
- Most `_060_real_*` handlers are sample wrappers that clear exception state in a temporary FSAVE frame and then branch to `trap`.
- `_060_real_bsun` instead clears the NaN bit in `%fpsr` before branching to `trap`.
- `_060_real_fpu_disabled` re-enables the FPU through `movec pcr`, rewrites the current PC in the stacked frame, and returns with `rte`.
- The `_060_fpsp_*` entry symbols are pure branch trampolines into offsets relative to `_FP_CALL_TOP`.
- `_FP_CALL_TOP` itself is a 128-byte table of relative offsets to real handlers and memory-access call-outs.

## Dependencies
- Includes `<linux/linkage.h>`.
- Assumes external `trap`, `_060_real_trace`, `_060_real_access`, `_060_isp_done`, and the various memory-access helpers supplied by `os.S` or the surrounding kernel.

## Integration Points
- Serves as the call-out contract between the binary 060 FPSP core and the operating system.
- The relative-offset table must match the package’s expected layout exactly, making this file structurally critical even though much of the behavior is placeholder.

## Risks
- Comments repeatedly indicate these are sample routines; leaving them uncustomized may provide only generic `trap` behavior instead of full kernel policy.
- The `_FP_CALL_TOP` section size must remain exactly 128 bytes, so edits are structurally risky.
- Branch-offset layout is ABI-like; reordering entries breaks the package interface.

## Test/Build Signals
- No self-tests.
- Build-time correctness depends on the exact exported symbol set and the required 128-byte call-out table shape.
- Runtime validation should confirm each `_060_fpsp_*` vector reaches the intended real handler and that `_060_real_fpu_disabled` actually resumes the faulting instruction.
