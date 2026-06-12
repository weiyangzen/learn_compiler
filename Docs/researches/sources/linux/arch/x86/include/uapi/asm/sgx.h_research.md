# Research: sources/linux/arch/x86/include/uapi/asm/sgx.h

## Purpose
Defines the userspace ABI for Intel SGX enclave management on x86, including enclave creation, page addition, initialization, provisioning, permissions changes, type changes, removal, and enclave run metadata.

## Important APIs/Data Structures
Major interfaces are `enum sgx_page_flags`, ioctls such as `SGX_IOC_ENCLAVE_CREATE`, `SGX_IOC_ENCLAVE_ADD_PAGES`, `SGX_IOC_ENCLAVE_INIT`, `SGX_IOC_ENCLAVE_PROVISION`, `SGX_IOC_ENCLAVE_RESTRICT_PERMISSIONS`, `SGX_IOC_ENCLAVE_MODIFY_TYPES`, `SGX_IOC_ENCLAVE_REMOVE_PAGES`, the structures `sgx_enclave_*`, `sgx_enclave_run`, and the handler typedefs `sgx_enclave_user_handler_t` and `vdso_sgx_enter_enclave_t`.

## Control Flow
Userspace constructs enclave control blocks, issues ioctls to `/dev/sgx_*` style devices, and then enters the enclave using the vDSO entry contract. The `sgx_enclave_run` structure is the shared state for enclave enter/exit and exception handling.

## Dependencies
Includes Linux types and ioctl headers. It is tightly coupled to x86 SGX driver behavior and vDSO entry glue.

## Integration Points
Connects enclave-aware runtimes with the x86 SGX kernel subsystem and the userspace enclave entry mechanism.

## Risks
High security sensitivity. Structure layout, permission-change semantics, and run-state fields must be exact to preserve enclave isolation and correct exception handling.

## Test/Build Signals
Build signal is SGX userspace and kernel header compilation. Runtime signal is successful enclave lifecycle operations and correct enclave enter/exit behavior.
