# Research: sources/llvm-project/bolt/test/runtime/X86/lit.local.cfg

## Purpose
This lit local configuration restricts the surrounding runtime X86 test directory to X86-compatible hosts.

## Important APIs/data structures
It reads `config.host_arch` and sets `config.unsupported = True` when the host architecture is not one of `x86`, `X86`, or `x86_64`.

## Control flow
The file executes at lit discovery time. A single conditional marks the directory unsupported for non-X86 targets.

## Dependencies
It depends on LLVM lit's `config` object and host architecture detection.

## Integration points
The configuration gates all tests in `bolt/test/runtime/X86`, preventing X86 assembly and runtime tests from running in incompatible environments.

## Risks
The architecture list is narrow and string-based; new host architecture spellings would require updates. It does not distinguish 32-bit and 64-bit feature needs beyond the broad host family.

## Test/build signals
The signal is lit test selection: on non-X86 hosts these tests should be reported unsupported rather than failed.
