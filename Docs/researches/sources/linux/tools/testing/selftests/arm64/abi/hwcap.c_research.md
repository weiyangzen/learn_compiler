# Research: sources/linux/tools/testing/selftests/arm64/abi/hwcap.c

## Purpose
This kselftest validates consistency between arm64 HWCAP auxiliary-vector bits, `/proc/cpuinfo` feature strings, and expected signal behavior when executing feature-specific instructions.

## Important APIs/Data Structures
It defines many small instruction probes, `struct hwcap_data` entries mapping feature names to auxv selectors, HWCAP bits, cpuinfo strings, and optional SIGILL/SIGBUS probe callbacks. It uses `getauxval()`, `/proc/cpuinfo`, `sigaction()`, and kselftest reporting.

## Control Flow
`main()` plans three checks per HWCAP entry. For each feature, it compares auxv presence with cpuinfo, installs a signal handler, executes the SIGILL probe if available, and only runs SIGBUS probing when SIGILL was not raised. Signal handlers advance the program counter past the faulting instruction.

## Dependencies
The test depends on arm64 kernel headers, architectural instruction support in the assembler/compiler, auxv feature reporting, `/proc/cpuinfo`, and signal frame layout.

## Integration Points
Built by the arm64 ABI Makefile as `hwcap`. It is part of the arm64 ABI kselftest collection.

## Risks
Some missing-feature instruction traps are not reliable on all hardware, so the table marks reliability and skips uncertain checks. New HWCAP bits require matching instruction probes and cpuinfo strings to keep coverage coherent.

## Test/Build Signals
Kselftest output includes `cpuinfo_match_*`, `sigill_*`, and `sigbus_*` results for each feature. Skips are expected for probes without reliable signal behavior.
