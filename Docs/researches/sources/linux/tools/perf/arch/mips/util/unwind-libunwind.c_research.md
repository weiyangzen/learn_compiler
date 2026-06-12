# Research: sources/linux/tools/perf/arch/mips/util/unwind-libunwind.c

## Purpose
- Translates libunwind register identifiers into perf sampled-register identifiers for MIPS.

## Important APIs/Data Structures
- `libunwind__arch_reg_id(int regnum)` is the architecture mapping hook consumed by perf's unwind layer.
- Range cases map `UNW_MIPS_R1...R25`, `R28...R31`, and `PC` into perf MIPS register enums.
- `-EINVAL` signals unsupported or invalid libunwind register IDs.

## Control Flow
- The unwinder passes a libunwind register number into the mapper.
- The mapper returns the matching `PERF_REG_*` enum for supported registers and reports an error for unknown values.

## Dependencies
- Depends on libunwind architecture register constants and perf's architecture `perf_regs.h`.
- Included only when the perf build enables libunwind support for this architecture.

## Integration Points
- Bridges `util/unwind` with architecture-specific sampled register numbering.
- Supports the MIPS registers that perf samples for DWARF unwinding.

## Risks
- Wrong mappings corrupt unwound callchains by reading unrelated sample register slots.
- New libunwind register constants require explicit handling or they fail with `-EINVAL`.

## Test/Build Signals
- Build signal is successful libunwind-enabled perf compilation for the architecture.
- Runtime signal is successful DWARF callchain unwinding in perf tests or live callchain recording.
