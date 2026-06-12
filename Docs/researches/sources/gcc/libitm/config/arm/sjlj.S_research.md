# Research: sources/gcc/libitm/config/arm/sjlj.S

## Purpose
Implements ARM transactional entry and longjmp restoration in assembly, including optional preservation of VFP and iWMMXt state. It provides the ABI-facing `_ITM_beginTransaction` stub for ARM and the abort-path restoration helper.

## Important APIs/Data Structures
Exports `_ITM_beginTransaction` and hidden `GTM_longjmp`, uses `GTM_hwcap` for runtime feature checks, and relies on `asmcfi.h` plus a family of `ldaddr` address-materialization macros for PIC and FDPIC variants. The saved layout matches `config/arm/target.h`’s `gtm_jmpbuf`.

## Control Flow
The begin stub saves preserved general registers, allocates space for FP/vector state, checks `GTM_hwcap`, conditionally stores VFP and iWMMXt registers, and then calls `GTM_begin_transaction`. `GTM_longjmp` mirrors the process by conditionally restoring those optional register files, restoring preserved core registers, reestablishing the caller stack, and branching to the saved PC.

## Dependencies
Depends on `hwcap.h`, `asmcfi.h`, target PIC/FDPIC mode, and the global initialized in `hwcap.cc`. The generic transaction lifecycle in `beginend.cc` depends on this file to materialize the ARM jump buffer before calling into C++.

## Integration Points
This is the ARM-specific ABI bridge for transactional begin and abort. It integrates hardware capability discovery, unwind metadata, and the ARM jump-buffer layout into a single entry/exit implementation.

## Risks
Because the code avoids emitting direct VFP instructions for non-VFP multilibs, it uses coprocessor encodings that are harder to validate and easier to break with toolchain drift. Any disagreement between runtime `GTM_hwcap`, assembly branching, and `gtm_jmpbuf` layout would corrupt abort recovery.

## Test/Build Signals
Important signals are ARM tests that abort transactions on VFP and non-VFP systems, plus builds in PIC/FDPIC and Thumb2 modes. Unwind and return-path correctness under longjmp is the key behavioral check.
