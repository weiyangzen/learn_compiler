# Research: sources/llvm-project/lldb/test/API/linux/aarch64/fpmr/TestAArch64LinuxFPMR.py

## Purpose

This LLDB API test verifies reading and writing the AArch64 Linux Floating Point Mode Register (`fpmr`) in both live-process and core-file scenarios. It checks the raw 64-bit register value and, when XML register descriptions are available, decoded register fields.

## Important APIs/Data Structures

`AArch64LinuxFPMR` derives from `TestBase` and sets `NO_DEBUG_INFO_TESTCASE = True`. Constants `EXPECTED_FPMR` and `EXPECTED_FPMR_FIELDS` encode the expected value and field names. The test uses decorators `skipUnlessArch`, `skipUnlessPlatform`, and `skipIfLLVMTargetMissing`, helpers `self.isAArch64FPMR()`, `self.hasXMLSupport()`, `lldbutil.run_break_set_by_file_and_line`, `self.expect`, `self.runCmd`, and LLDB process state checks.

## Control Flow

`test_fpmr_register_live()` skips when FPMR is unavailable, builds `main.c`, loads `a.out`, sets a source breakpoint, runs to it, verifies `register read --all` includes `fpmr`, optionally checks field decoding, writes a new `fpmr` value, runs an expression to prove LLDB preserves the written value across expression evaluation, then continues and expects process exit status `0`. `test_fpmr_register_core()` opens a fixed `corefile` and performs equivalent read/field checks without running an inferior.

## Dependencies

The test depends on Linux AArch64 hardware/kernel support for FPMR, LLDB target support for AArch64, the `main.c` inferior, and a checked-in core file. Field decoding depends on XML register description support.

## Integration Points

The live test integrates LLDB register commands with an inferior that writes and reads the system register directly. The core test integrates LLDB's ELF-core register note parsing with the same expected register value and field presentation.

## Risks

FPMR support is hardware and kernel dependent, so environment detection must be accurate to avoid false failures. Register field names or XML availability can vary by LLDB configuration. Expression evaluation may temporarily alter registers, so preservation across `p expr_func()` is an important regression point.

## Test and Build Signals

Passing live signals include stopping at the source breakpoint, reading `fpmr = 0x0000002a00000005`, successfully writing the inverted value, preserving it after expression evaluation, and exiting with status `0`. Passing core-file signals include opening `corefile` and showing the same expected register and decoded fields.
