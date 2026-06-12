# Research: sources/linux/arch/x86/include/asm/kvm-x86-ops.h

## Purpose
Enumerates the x86 KVM backend operation slots through macros so the build can generate static-call declarations, definitions, and update sites from a single authoritative list.

## Important APIs/Data Structures
- The header is primarily a forwarding or symbol-declaration surface with no substantial local API beyond inclusion itself.

## Control Flow
There is no direct runtime code here. The including context defines `KVM_X86_OP*` macros, includes this file, and receives one expansion per supported operation name with optional or return-zero semantics encoded by the chosen macro family.

## Dependencies
- No direct includes; consumers depend on the includer to supply surrounding type context where needed.
- Build signal from the file itself: approximately 156 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Shared by KVM x86 core code and backend selection logic so VMX/SVM-style implementations can populate a consistent operation table without hand-maintaining parallel lists.

## Risks
This file is list-driven infrastructure: missing or misclassified operations desynchronize static-call plumbing and backend capability assumptions across KVM.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
