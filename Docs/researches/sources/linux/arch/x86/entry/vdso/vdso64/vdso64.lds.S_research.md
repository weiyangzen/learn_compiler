# Research: sources/linux/arch/x86/entry/vdso/vdso64/vdso64.lds.S

## Purpose
Defines the 64-bit x86 vDSO linker/version script by combining the shared layout with the native 64-bit exported symbol policy.

## Important APIs/Data Structures
The file sets `BUILD_VDSO64`, includes `common/vdso-layout.lds.S`, and exports symbols under a single `LINUX_2.6` version block, including both public aliases and internal `__vdso_*` names for time, gettimeofday, getcpu, time, clock_getres, optional `__vdso_sgx_enter_enclave`, and `getrandom`.

## Control Flow
At link time the script imports the common memory layout and then defines which symbols remain globally visible in the final `linux-vdso.so.1` image.

## Dependencies
Depends on the shared linker layout and on object files that define the exported functions, especially `vclock_gettime`, `vgetcpu`, `vgetrandom`, and optionally `vsgx`.

## Integration Points
This script is the public ABI surface for native 64-bit x86 vDSO consumers. It determines which fast-path functions libc and direct callers can resolve at runtime.

## Risks
Wrong exports here can remove expected public aliases, expose internal-only names unexpectedly, or desynchronize SGX/getrandom support from the actual object list. Because the vDSO is a stable user ABI surface, even small changes are consequential.

## Test/Build Signals
Build signals are successful linking and correct dynamic symbol/version output. Runtime signals are that 64-bit processes can resolve and call the expected vDSO interfaces, with SGX and getrandom present only when configured.
