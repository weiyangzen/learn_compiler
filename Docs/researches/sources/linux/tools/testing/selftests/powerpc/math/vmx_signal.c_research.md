# Research: sources/linux/tools/testing/selftests/powerpc/math/vmx_signal.c

## Purpose
Validates preservation of Altivec/VMX register state across signal delivery and signal return.

## Important APIs/Data Structures
Defines `signal_vmx_sig()`, `test_signal_vmx()`, and `main()`. It uses Altivec vector types plus constants for iteration and thread scaling.

## Control Flow
Workers initialize VMX state, a signal handler runs during the workload, and after signal return the test compares vector registers against the expected state over repeated iterations.

## Dependencies
Includes pthread/process/time headers, `<altivec.h>`, `string.h`, and `utils.h`; linked with `vmx_asm.S`.

## Integration Points
Targets the signal frame path for vector registers and belongs to the math selftest generated binaries.

## Risks
Handlers and compiler-generated Altivec code can clobber registers if the assembly contract is wrong. Unsupported VMX must skip before vector instructions execute.

## Test/Build Signals
Successful `vmx_signal` build and repeated clean comparisons after signal return are the runtime success signals.
