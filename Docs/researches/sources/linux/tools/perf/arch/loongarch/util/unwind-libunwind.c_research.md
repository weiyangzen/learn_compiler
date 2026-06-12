# Research: sources/linux/tools/perf/arch/loongarch/util/unwind-libunwind.c

## Purpose
- Translates libunwind register identifiers into perf sampled-register identifiers for LoongArch.

## Important APIs/Data Structures
- `libunwind__arch_reg_id(int regnum)` is the architecture mapping hook consumed by perf's unwind layer.
- A switch maps `UNW_LOONGARCH64_R1` through `R31` plus `PC` to perf LoongArch register enums.
- `-EINVAL` signals unsupported or invalid libunwind register IDs.

## Control Flow
- The unwinder passes a libunwind register number into the mapper.
- The mapper returns the matching `PERF_REG_*` enum for supported registers and reports an error for unknown values.

## Dependencies
- Depends on libunwind architecture register constants and perf's architecture `perf_regs.h`.
- Included only when the perf build enables libunwind support for this architecture.

## Integration Points
- Bridges `util/unwind` with architecture-specific sampled register numbering.
- Supports general-purpose LoongArch64 registers and the program counter.

## Risks
- Wrong mappings corrupt unwound callchains by reading unrelated sample register slots.
- New libunwind register constants require explicit handling or they fail with `-EINVAL`.

## Test/Build Signals
- Build signal is successful libunwind-enabled perf compilation for the architecture.
- Runtime signal is successful DWARF callchain unwinding in perf tests or live callchain recording.
