# Research: sources/llvm-project/libunwind/src/libunwind.cpp

## Purpose

`libunwind.cpp` implements the core local `unw_*` API over libunwind's `AbstractUnwindCursor` abstraction. It creates cursors, reads and writes registers, advances frames, resumes execution, queries procedure metadata, manages dynamic DWARF unwind registrations, exposes Apple dynamic-section callbacks, and provides debug logging hooks.

## Important APIs and Data Structures

Important exported or aliased functions include `__unw_init_local`, `__unw_get_reg`, `__unw_set_reg`, `__unw_get_fpreg`, `__unw_set_fpreg`, `__unw_step`, `__unw_step_stage2`, `__unw_get_proc_info`, `__unw_resume_with_frames_walked`, `__unw_resume`, `__unw_get_proc_name`, `__unw_is_fpreg`, `__unw_regname`, `__unw_is_signal_frame`, `__unw_strerror`, dynamic FDE/eh-frame registration routines, and Apple dynamic unwind-section finder APIs. It owns `LocalAddressSpace::sThisAddressSpace` and `unw_local_addr_space`.

## Control Flow

`__unw_init_local` selects a `Registers_*` class at compile time, placement-news an `UnwindCursor`, and initializes frame info from the IP. Accessor APIs validate registers through the cursor. `__unw_set_reg` has special IP handling: it retrieves current FDE info, may adjust SP by `info.gp`, verifies AArch64 pointer authentication when enabled, updates IP, and reloads unwind info. Resume APIs notify ASan when present and call `jumpto`. Dynamic registration decodes FDEs and updates `DwarfFDECache`.

## Dependencies

The file depends on `<libunwind.h>`, `<unwind.h>` through `libunwind_ext.h`, `AddressSpace.hpp`, `UnwindCursor.hpp`, DWARF parser/cache classes, ASan interfaces, Apple `RWMutex`, and target register classes. Feature macros from `config.h` gate SJLJ/wasm exclusion, AIX helpers, ARM VFP, DWARF support, and Apple extensions.

## Integration Points

This is the public C ABI implementation used by programs, C++ exception runtimes, and tests. It bridges assembly context capture/restoration, address-space lookup, cursor stepping, DWARF/compact/SEH/EHABI-specific unwinding, and dynamic JIT/unwind metadata registration.

## Risks

Register validation must match architecture register classes. IP mutation is security-sensitive on pointer-authenticated AArch64 and semantically sensitive for JITs. Dynamic FDE parsing must tolerate malformed metadata without poisoning the cache. Apple callback registration is protected by locks but fixed-size. Resume paths do not return on success, so sanitizer and shadow-stack interactions matter.

## Test and Build Signals

Direct signals include `libunwind_01.pass.cpp`, `libunwind_02.pass.cpp`, `unw_resume.pass.cpp`, `unw_getcontext.pass.cpp`, `bad_unwind_info.pass.cpp`, `set_non_null_pc_outside_of_function_cfi_bounds.pass.cpp`, `frameheadercache_test.pass.cpp`, and dynamic `.eh_frame` tests. Build signals include target-specific register selection compiling for each supported architecture.
