# Research: sources/linux/arch/s390/kernel/vmcore_info.c

## Purpose
- Records s390-specific crash dump metadata into vmcoreinfo and exposes the physical vmcoreinfo note address through absolute lowcore for dump tools.

## Important APIs and Data Structures
- `arch_crash_save_vmcoreinfo()`: architecture hook invoked when preparing crash dump metadata.
- Records symbols/values for `lowcore_ptr`, `high_memory`, `__samode31`, `__eamode31`, `__identity_base`, KASLR offsets, and lowcore array length.

## Control Flow
- Appends symbol/offset strings to the generic vmcoreinfo buffer, fetches the absolute lowcore, stores `paddr_vmcoreinfo_note()` into `abs_lc->vmcore_info`, and writes the lowcore back.

## Dependencies
- Generic vmcoreinfo helpers, lowcore accessors, KASLR helpers, and symbols exported by the s390 linker/boot setup.

## Integration Points
- Crash analysis tooling for s390 depends on these extra fields to locate lowcore structures, AMODE31 boundaries, and relocated kernel addresses in dumps.

## Risks
- Stale or wrong offsets make dump analysis unreliable even when the crash dump itself is intact.

## Test/Build Signals
- Validation is mostly postmortem: vmcoreinfo should contain the s390-specific keys and dump tools should resolve kernel/lowcore structures correctly.
