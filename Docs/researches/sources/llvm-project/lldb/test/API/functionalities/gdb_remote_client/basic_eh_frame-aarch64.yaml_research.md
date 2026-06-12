# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/basic_eh_frame-aarch64.yaml

## Purpose
Provides a minimal AArch64 ELF with `.text`, `.eh_frame`, and symbol `foo` for unwind display tests.

## Important APIs and Data Structures
ELF64 AArch64 header, executable `.text`, allocatable `.eh_frame`, and a global `foo` symbol.

## Control Flow
The test harness materializes it, LLDB loads it as a target, and remote XML supplies register/architecture metadata.

## Dependencies
Used by `TestQemuAArch64TargetXml.py`.

## Integration Points
Connects object-file CFI to remote target XML register augmentation.

## Risks
CFI bytes and symbol value are tightly coupled to `image show-unwind -n foo` expectations.

## Test and Build Signals
The signal is indirect: dependent LLDB API tests should be able to materialize the fixture and observe the expected module, section, symbol, or debug-info behavior.
