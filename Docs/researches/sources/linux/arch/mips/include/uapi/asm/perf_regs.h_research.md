# Research: sources/linux/arch/mips/include/uapi/asm/perf_regs.h

## Purpose
Enumerates the MIPS register IDs exposed to perf sample users. It defines the stable numbering for `PERF_SAMPLE_REGS_USER`/`INTR` style payloads.

## Important APIs/Data Structures
Key enums: `enum perf_event_mips_regs`.

## Control Flow
Enum declaration only.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Used by perf userspace tooling and kernel perf code when serializing register snapshots.

## Risks
ABI visible. Renumbering corrupts tooling interpretation of captured register sets.

## Test/Build Signals
The file is mostly declarative and is centered on exported types rather than callable code paths.
