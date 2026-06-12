# Research: sources/linux/arch/x86/kernel/cpu/sgx/encls.h

## Purpose
This header wraps SGX privileged ENCLS instructions in inline helpers and normalizes their return/error semantics for kernel callers.

## Important APIs/data structures
- Error helpers:
  - `ENCLS_TRAPNR()`
  - `ENCLS_WARN()`
  - `encls_faulted()`
  - `encls_failed()`
- Inline ENCLS wrappers:
  - `__ecreate()`, `__eextend()`, `__eadd()`, `__einit()`
  - `__eremove()`, `__edbgwr()`, `__edbgrd()`
  - `__etrack()`, `__eldu()`, `__eblock()`, `__epa()`, `__ewb()`
  - `__emodpr()`, `__emodt()`, `__eaug()`, `__eupdatesvn()`
- Internal assembly helper macros `__encls_ret_N` and `__encls_N`.

## Control flow
Each wrapper emits inline assembly for `encls`, attaches an exception-table entry with SGX-specific fault handling, and returns either zero, an SGX error code, or a fault-tagged trap number depending on the instruction class. Callers use `encls_faulted()`/`encls_failed()` to distinguish page faults and SGX-returned status.

## Dependencies
- x86 assembly/extable infrastructure.
- SGX architectural constants and page structures.
- Trap numbers from x86 exception headers.

## Integration points
- Central low-level execution layer used by all SGX implementation files.
- Encapsulates user-pointer-sensitive operations in KVM virtualization support as well.

## Risks
- Return conventions differ between ENCLS leaves; misuse of `encls_faulted()` versus `encls_failed()` can mis-handle errors.
- Inline assembly and exception-table semantics are architecture-specific and fragile under refactor.

## Test/build signals
- Build signal includes successful assembly of the `encls` wrappers on supported x86 configs.
- Runtime validation is pervasive: all SGX operations depend on these wrappers behaving correctly.
