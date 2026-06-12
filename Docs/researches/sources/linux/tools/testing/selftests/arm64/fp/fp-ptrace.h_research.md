# Research: sources/linux/tools/testing/selftests/arm64/fp/fp-ptrace.h

## Purpose
Shared flag header for the FP ptrace C and assembly files. It gives both sides identical symbolic names for SVCR state and for optional architectural feature bits passed into `load_and_save()`.

## Important APIs/Data Structures
Defines `SVCR_SM`, `SVCR_ZA`, and their shifts. Defines `HAVE_SVE`, `HAVE_SME`, `HAVE_SME2`, `HAVE_FA64`, and `HAVE_FPMR` plus their bit positions. There are no functions or structs.

## Control Flow
No runtime control flow. The constants are compiled into `fp-ptrace.c` and `fp-ptrace-asm.S`; the C side constructs a bitmask and the assembly side branches with `tbz` against the shift constants.

## Dependencies
The header is standalone and guarded by `FP_PTRACE_H`. It intentionally avoids UAPI includes so it can be consumed by assembly.

## Integration Points
Used by `fp-ptrace.c` to describe detected auxv features and by `fp-ptrace-asm.S` to decide which register classes are safe to access.

## Risks
Changing bit positions without updating both C expectations and assembly branches would silently test the wrong feature combinations. The SVCR constants must match the architectural layout used by raw system-register writes in the assembly helper.

## Test/Build Signals
No standalone tests. Correctness is indirectly covered by `fp-ptrace` build/link success and by runtime pass/fail of the feature-specific ptrace cases.
