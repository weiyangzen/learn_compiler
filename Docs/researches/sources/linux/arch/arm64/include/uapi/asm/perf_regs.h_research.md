# Research: sources/linux/arch/arm64/include/uapi/asm/perf_regs.h

## Purpose
- Enumerates the ARM64 register IDs used by perf user interfaces.

## Important APIs/data structures
- `enum perf_event_arm_regs` assigns indices for `X0` through `PC`, defines `PERF_REG_ARM64_MAX`, and reserves `PERF_REG_ARM64_VG` as an extended pseudo-register for SVE vector granule.
- `PERF_REG_EXTENDED_MASK` marks the extended register bit.

## Control flow
- Perf userspace tools index sample register masks and arrays using these constants; there is no local runtime logic.

## Dependencies
- Self-contained UAPI consumed by perf tooling.

## Integration points
- Connects perf's generic register-sampling protocol to the ARM64 register file, including SVE-aware extensions.

## Risks
- Enumeration values are ABI-visible to perf userspace; reordering or renumbering would corrupt sampled register interpretation.

## Test/build signals
- Perf record and decode flows are the practical validation path.
