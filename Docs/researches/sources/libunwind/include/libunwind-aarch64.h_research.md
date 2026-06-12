# Research: sources/libunwind/include/libunwind-aarch64.h

## Purpose
This is the AArch64 target ABI header for libunwind. It defines target word types, register numbers, unwind-context layout, and architecture-dispatched helper entry points used when building or consuming AArch64 unwind support.

## Important APIs/Data Structures
- Target macros: `UNW_TARGET`, `UNW_TARGET_AARCH64`, `UNW_TDEP_CURSOR_LEN`, `UNW_TDEP_NUM_EH_REGS`.
- Types: `unw_word_t`, `unw_sword_t`, `unw_tdep_fpreg_t`, `unw_tdep_proc_info_t`, `unw_tdep_save_loc_t`, `unw_tdep_context_t`, `unw_fpsimd_context_t`.
- Register enum `aarch64_regnum_t`, including GP registers, SIMD registers, pseudo-registers like `UNW_AARCH64_RA_SIGN_STATE`, `UNW_AARCH64_VG`, and canonical `UNW_TDEP_IP/SP/EH`.
- Linux-specific reduced `unw_sigcontext`.
- Entry points/macros: `unw_tdep_getcontext`, `unw_tdep_is_fpreg`.

## Control Flow
- The header maps DWARF/libunwind machine-independent logic onto AArch64 register numbering and context capture.
- `unw_tdep_getcontext` captures current machine state into the target context object; later unwinding code walks that state through cursor logic.
- Conditional Linux/Android context definitions trim `ucontext_t` usage to the fields libunwind actually needs.

## Dependencies
- Standard integer, context, and alignment headers plus `libunwind-common.h` and `libunwind-dynamic.h`.
- Generated/common libunwind macros determine symbol naming and cross-arch dispatch.

## Integration Points
- Public architecture header selected by `Makefile.am` for AArch64 builds.
- Used by machine-independent cursor/unwind code, DWARF readers, and any caller interacting with AArch64 register IDs or contexts.

## Risks
- Register numbering must stay aligned with ABI expectations and DWARF mappings.
- The custom reduced Linux context struct is a maintenance risk when kernel/ucontext layouts evolve.
- `UNW_TDEP_CURSOR_LEN` changes are ABI-relevant because users allocate cursors by size contract.

## Test/Build Signals
- Signals come from successful AArch64 configure/build selection and AArch64 backtrace/unwind tests in native or cross/QEMU CI.
- Compile failures around `ucontext` fields or SIMD register handling would surface quickly on target builds.
