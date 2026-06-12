# Research: sources/llvm-project/libunwind/test/aarch64_za_unwind.pass.cpp

## Purpose

This test verifies that libunwind handles AArch64 SME lazy ZA saves when unwinding and resuming. It checks that unwinding disables ZA, commits the lazy save, clears TPIDR2_EL0, and preserves expected saved data.

## Important APIs and Data Structures

The test uses `unw_context_t`, `unw_cursor_t`, `unw_getcontext`, `unw_init_local`, `unw_step`, and `unw_resume`. It defines `TPIDR2Block` with a ZA save buffer and slice count, probes SME through Apple `sysctlbyname`, Linux `getauxval`, or `elf_aux_info`, and uses inline instruction encodings for SME system registers.

## Control Flow

`main` skips successfully when SME is unavailable. Otherwise `za_function_with_lazy_save` starts ZA, sizes and fills a save buffer, installs a lazy-save block in TPIDR2_EL0, verifies ZA is on, calls `private_za`, and expects resume to return with ZA off, TPIDR2_EL0 zero, and the save buffer zeroed.

## Dependencies

The test requires AArch64 and excludes Windows. It depends on SME hardware/OS exposure to run the full path, libunwind's AArch64 ZA-disable helper, and platform auxiliary-vector or sysctl support for feature detection.

## Integration Points

It directly exercises `UnwindRegistersSave.S`'s `__libunwind_Registers_arm64_za_disable` support and the AArch64 resume path reached from `unw_resume`.

## Risks

Inline `.inst` encodings assume SME instruction semantics and register availability. Feature detection must be conservative so non-SME systems pass by skipping. Runtime behavior is sensitive to OS lazy-save ABI details.

## Test and Build Signals

Expected output is diagnostic `pass` lines and status 0. Full validation occurs only on SME-capable systems; otherwise the skip-by-success path confirms graceful handling of missing hardware.
