# Research: sources/linux/tools/perf/arch/loongarch/Makefile

## Purpose
- Declares the perf build capability switch for the LoongArch architecture subtree.

## Important APIs/Data Structures
- `PERF_HAVE_JITDUMP := 1` is the only make variable exported by this file.
- The SPDX marker records the file license as `GPL-2.0`.

## Control Flow
- The perf build system includes the architecture Makefile and observes the variable assignment during feature selection.
- There is no conditional logic; every build using this architecture subtree gets JIT dump support enabled.

## Dependencies
- Depends on the surrounding perf Makefile infrastructure honoring `PERF_HAVE_JITDUMP`.
- Does not include source files directly and has no runtime dependencies.

## Integration Points
- Feeds architecture capability information into the tools/perf build.
- Enables JIT dump support for perf features that consume JIT symbol metadata.

## Risks
- The assignment is broad; if an architecture loses working JIT dump support, this file would still advertise it.
- Because the file is tiny, regressions are more likely to come from build-system interpretation than local logic.

## Test/Build Signals
- A successful perf build for LoongArch should see `PERF_HAVE_JITDUMP` set.
- No standalone test exists for this file; build inclusion is the signal.
