# Research: sources/linux/tools/testing/selftests/powerpc/copyloops/stubs.S

## Purpose
Supplies minimal helper symbols required by imported copyuser assembly when running outside the kernel.

## Important APIs/Data Structures
Defines `enter_vmx_ops`, `exit_vmx_ops`, and `__copy_tofrom_user_base` stubs using `FUNC_START` from `asm/ppc_asm.h`.

## Control Flow
The stubs either return or branch as needed to satisfy calls made by optimized copy routines during tests.

## Dependencies
Depends on the copyloops asm macro shim and link composition chosen by the Makefile.

## Integration Points
Linked into most copyloop validator targets so kernel assembly can resolve expected helper names.

## Risks
Too-thin stubs can hide missing state setup, especially around VMX enable/disable behavior.

## Test/Build Signals
Successful link of copyloop targets is the build signal; runtime failures may expose insufficient stub behavior.
