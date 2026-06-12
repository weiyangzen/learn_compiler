# Research: sources/linux/tools/testing/selftests/x86/test_mremap_vdso.c

## Purpose
Checks whether the vDSO mapping is sealed against `mremap()` movement and reports behavior through `/proc/self/smaps` flags.

## Important APIs/Data Structures
Defines `try_to_remap()`, `vdso_sealed()`, constants for `VDSO_NAME`, `VMFLAGS`, `MSEAL_FLAGS`, and uses auxv/syscall memory APIs.

## Control Flow
`main()` locates the vDSO with `AT_SYSINFO_EHDR`, inspects smaps to determine sealing flags, attempts to remap the vDSO, and compares the kernel result with expected sealed/unsealed behavior.

## Dependencies
Uses `getauxval`, `mremap`, `/proc/self/smaps`, mmap flags, errno, and vDSO naming conventions.

## Integration Points
Tests user-visible protection of the kernel-provided vDSO mapping and memory sealing policy.

## Risks
Procfs parsing can break if smaps formatting changes; kernels without vDSO sealing may legitimately behave differently and require skip/expectation handling.

## Test/Build Signals
Pass requires remap success/failure to align with detected sealing flags; build is a normal C selftest build with GNU extensions.
