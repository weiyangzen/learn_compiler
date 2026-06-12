# Research: sources/linux/arch/powerpc/kernel/vdso/vgettimeofday.c

## Purpose
This file supplies the PowerPC C wrappers for vDSO time APIs, forwarding architecture-specific entry points to the shared common vDSO time helpers.

## Important APIs/Data Structures
- On PPC64: `__c_kernel_clock_gettime()` and `__c_kernel_clock_getres()` call the common 64-bit helpers.
- On 32-bit: separate wrappers exist for 32-bit and time64 forms of `clock_gettime` and `clock_getres`.
- Shared wrappers `__c_kernel_gettimeofday()` and `__c_kernel_time()` call `__cvdso_gettimeofday_data()` and `__cvdso_time_data()`.
- All helpers receive a `const struct vdso_time_data *vd` pointer supplied by the assembly layer.

## Control Flow
Every function is a thin forwarding shim: receive user arguments plus the datapage pointer, call the corresponding common helper, and return the result.

## Dependencies
- Common vDSO time helpers (`__cvdso_*` family).
- Type definitions from Linux time headers and the shared `vdso_time_data` contract.

## Integration Points
- Paired with the assembly ABI wrappers in `gettimeofday.S`.
- Consumes the vvar/datapage mapping installed by `vdso.c`.

## Risks
- Low local complexity, but wrappers must stay aligned with the exact calling convention expected by the assembly layer and by the common helpers.
- 32-bit and 64-bit variants export slightly different symbol sets, so ABI consistency matters.

## Test/Build Signals
- Built into both vDSO variants through special Makefile rules.
- Verified in practice through vDSO-backed time syscalls returning correct values.
