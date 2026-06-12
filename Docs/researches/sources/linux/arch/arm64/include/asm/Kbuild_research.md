# Research: sources/linux/arch/arm64/include/asm/Kbuild

## Purpose
This Kbuild fragment describes which arm64 `asm/` headers are generated versus inherited from generic code, and which syscall-header artifacts should be exported as part of the architecture build.

## Important APIs/Data Structures
- `syscall-y` lists generated syscall tables and compatibility syscall headers.
- `generic-y` declares generic headers reused by arm64 from the common `asm-generic` set.
- `generated-y` names generated architecture headers such as `cpucap-defs.h`, `kernel-hwcap.h`, and `sysreg-defs.h`.

## Control Flow
- There is no runtime logic; Kbuild consumes these lists during header generation and installation.
- The file effectively defines the architecture/header layering used by the arm64 build.

## Dependencies
- Consumed by the Linux build system.
- Depends on generated sources produced elsewhere in the arch build, such as syscall tables and system-register definition files.

## Integration Points
- Controls which headers are visible to kernel and tooling consumers under `arch/arm64/include/asm`.
- The `generic-y` list documents where arm64 intentionally reuses generic locking, memory-zone, and user-structure headers.

## Risks
- Missing entries can cause installed-header gaps or stale generated files.
- Incorrect classification between `generic-y` and architecture-specific headers can create subtle include mismatches.

## Test/Build Signals
- Build correctness is the main signal: generated header creation and include resolution depend on this file.
- Header-install or syscall-table generation failures would surface quickly if these lists drift.
