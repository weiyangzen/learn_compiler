# Research: sources/linux/arch/x86/entry/vdso/vdso64/vsgx.S

## Purpose
Implements the vDSO helper `__vdso_sgx_enter_enclave`, which performs SGX `ENCLU` leaf execution from user space while packaging exit and exception details in a `struct sgx_enclave_run`.

## Important APIs/Data Structures
The main symbol is `__vdso_sgx_enter_enclave`. The file defines offsets for fields in `struct sgx_enclave_run`, uses `ENCLU` leaves from `<asm/enclu.h>`, and emits a vDSO exception-table entry with `_ASM_VDSO_EXTABLE_HANDLE(.Lenclu_eenter_eresume, .Lhandle_exception)`.

## Control Flow
The function validates the requested leaf and checks that the reserved area in the run structure is zeroed. It loads TCS and AEP, executes `ENCLU`, records normal `EEXIT`, and optionally calls a user-supplied exit handler with an aligned stack; a positive return value from the handler requests another `ENCLU` leaf, enabling resume loops. If `ENCLU` faults, the vDSO exception handler redirects execution to `.Lhandle_exception`, which stores vector, error code, and address into the run structure before following the same user-handler path.

## Dependencies
Depends on SGX instruction semantics, the vDSO exception-table machinery from `extable.h`, and the 64-bit vDSO linker exporting the symbol only when `CONFIG_X86_SGX` is enabled.

## Integration Points
This helper is a user-visible part of the SGX ABI surface exposed through the x86 vDSO. It relies on `extable.c` to convert enclave-entry faults into structured returns rather than immediate process death.

## Risks
This is high-risk code because it bridges privilege-sensitive enclave control flow and ordinary user callbacks. Stack alignment, reserved-area validation, callback recursion, and exception fixup must all remain exact to avoid misreporting enclave state or breaking resume behavior.

## Test/Build Signals
Build signals are successful assembly when SGX is enabled and correct export from `vdso64.lds.S`. Runtime signals are successful enclave enter/resume cycles, structured exception reporting through `sgx_enclave_run`, and correct invocation of user exit handlers without corrupting the calling stack.
