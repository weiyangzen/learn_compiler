# Research: sources/linux/tools/arch/arm64/include/asm/cputype.h

## Purpose
- Provides arm64 CPU identity constants and helpers for decoding MPIDR/MIDR values in tool-side code that needs the same CPU model knowledge as the kernel.

## Important APIs/Data Structures
- `MPIDR_*` and `MIDR_*` masks extract affinity, implementor, architecture, part number, variant, and revision fields.
- `MIDR_CPU_MODEL()`, `MIDR_CPU_VAR_REV()`, `MIDR_RANGE()`, `MIDR_REV_RANGE()`, and `MIDR_ALL_VERSIONS()` build match descriptors.
- `struct midr_range` and `struct target_impl_cpu` encode CPU model/revision ranges and implementor-targeted errata callbacks.
- `is_midr_in_range()`, `is_midr_in_range_list()`, `read_cpuid_id()`, `read_cpuid_mpidr()`, `read_cpuid_implementor()`, `read_cpuid_part_number()`, and `read_cpuid_cachetype()` are the inline access helpers exposed by the header.
- Large `ARM_CPU_PART_*`, vendor `*_CPU_PART_*`, and `MIDR_*` tables name supported Arm, Cavium, Broadcom, Qualcomm, NVIDIA, Fujitsu, HiSilicon, Apple, Ampere, and Microsoft CPU IDs.

## Control Flow
- The macros first isolate raw bitfields, then compose normalized CPU model values that ignore revision unless a range helper includes it.
- `midr_is_cpu_model_range()` compares model bits first and then checks variant/revision bounds.
- `is_midr_in_range_list()` iterates until a zero-model sentinel and returns true on the first matching range.
- The read helpers defer to system-register access macros from `sysreg.h`; on non-kernel tool builds they mainly serve consumers that compile shared kernel-style helpers.

## Dependencies
- Depends on integer typedefs such as `u32`/`u64`, `bool`, `ULONG_MAX`, `_AT()`, and system-register helpers made available by the surrounding Linux tools include environment.
- Uses `SYS_*` register encodings from the arm64 sysreg header for CPUID accessors.

## Integration Points
- Consumed by arm64 perf and other Linux tools code that classifies CPU models for errata, PMU behavior, or feature decoding.
- Integrated with generated/manual system register definitions through `read_cpuid(reg)` and `read_sysreg_s(SYS_...)`.
- The model constants must track architecture kernel headers so tool behavior matches runtime kernel CPU identification.

## Risks
- Because this mirrors architecture ABI or kernel-side definitions for tools, local edits can silently desynchronize perf, KVM, or utility builds from the kernel contract.
- CPU ID tables are high churn; missing a newly introduced part can make tools fail to apply model-specific handling.
- Range comparisons are sensitive to variant/revision packing, so changing masks can misclassify errata windows.

## Test/Build Signals
- Build signal is successful preprocessing or compilation of a tool that includes this header; there is no standalone unit test in the file itself.
- Useful review signal is diffing this header against the matching kernel arm64 `cputype.h` after architecture header syncs.
