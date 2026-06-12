# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfoPOSIX_arm64.h

## Purpose
This header declares the POSIX AArch64 register-info provider with support for optional and dynamically sized architectural extensions. It covers base GPR/FPU metadata plus SVE, streaming SVE/SME, pointer authentication, MTE, TLS, ZA/ZT, FPMR, GCS, and POE register sets.

## Important APIs/data structures
`SVEState` describes SVE/streaming modes. `RegisterInfoPOSIX_arm64` defines register-set mask bits, vector quadword sizing constants, and layout structs for GPR, FPU, exception, and debug data. Public APIs add optional register sets, configure SVE/ZA vector lengths, query extension presence, classify register numbers, and fetch offsets/register numbers for key dynamic registers. Private state includes cached per-vector-length tables, dynamic register infos/sets, per-set ranges, and collections backing dynamic set register arrays.

## Control flow
Construction selects base or SVE register tables and then optionally copies them into dynamic vectors before appending extension registers based on `Flags`. Vector length configuration may replace the active register-info pointer with a cached resized table or mutate the ZA entry size.

## Dependencies
It depends on `RegisterInfoAndSetInterface.h`, `lldb/Target/RegisterContext.h`, `lldb/Utility/Flags.h`, LLDB private headers, and standard `map`.

## Integration points
Native ARM64 register contexts use this class to describe what register sets are available for a process/core and to size SVE/SME data buffers at runtime. `RegisterFlagsDetector_arm64` can later attach bitfield metadata to some registers named here.

## Risks
Dynamic vector-backed register arrays must keep pointer stability after construction/configuration. Several getters assume optional collections are populated before use. Vector size changes affect offsets for all following registers, so stale cached offsets can break register reads/writes.

## Test/build signals
Tests should cover each mask bit independently and in combinations, SVE vector-length transitions, ZA resizing, optional register offset getters, and set membership. Build coverage must include both base and SVE table inclusion paths.
