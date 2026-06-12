# Research: sources/linux/tools/arch/x86/include/uapi/asm/svm.h

## Purpose
`svm.h` defines AMD SVM exit reason numbers, SEV-ES/SNP VMGEXIT event constants, termination reason encoding, and a name table macro for diagnostics.

## Important APIs/Data Structures
- `SVM_EXIT_*` constants cover control/debug register accesses, exceptions, interrupts, instructions, nested page faults, AVIC exits, VMGEXIT, and software-reserved exits.
- `SVM_VMGEXIT_*` constants describe GHCB-mediated events for encrypted guests.
- `SVM_VMGEXIT_TERM_REASON(reason_set, reason_code)` encodes termination detail fields.
- `SVM_EXIT_REASONS` expands to initializer pairs mapping exit codes to strings.

## Control Flow
There is no runtime control flow. Consumers can expand `SVM_EXIT_REASONS` into lookup tables or switch-like diagnostics.

## Dependencies
- Relies on architectural x86 exception vector constants such as `DE_VECTOR`, normally available from nearby KVM/x86 headers.
- Uses `u64` in the termination macro context; consumers need the appropriate typedefs.
- Tracks AMD SVM and SEV-ES/SNP architectural definitions.

## Integration Points
- KVM, VMMs, tracing tools, and diagnostics can print SVM exit names consistently.
- Encrypted guest support uses VMGEXIT constants for GHCB protocol events.
- Nested virtualization and AVIC handling depend on exact exit code values.

## Risks
- Numeric drift from AMD architecture or kernel definitions breaks exit decoding.
- The `SVM_EXIT_REASONS` macro is not exhaustive for every defined constant, so consumers must handle unknown values.
- Macro use requires compatible typedefs and vector constants in scope.

## Test/Build Signals
- Compile tests should instantiate a table from `SVM_EXIT_REASONS`.
- Runtime KVM tests should verify reported SVM exits map to expected names.
- SEV-ES/SNP tests should cover representative VMGEXIT events and termination reason encoding.
