# Research: sources/llvm-project/clang/test/Driver/mips-integrated-as.s

Source group: `group-005813-3ac6d15fb631`
Grouped report: `Docs/researches/groups/group-005813-3ac6d15fb631_research.md`

## `sources/llvm-project/clang/test/Driver/mips-integrated-as.s`
- Purpose: broad integrated-assembler conformance suite for MIPS driver option lowering.
- Important symbols/configuration: checks ABI lowering (`o32`, `eabi`, `n32`, `n64`), float mode, NaN mode, `mips16`, `micromips`, DSP/DSPR2/MSA, FP register models (`fp32`, `fpxx`, `fp64`, odd-spreg), `abicalls`, and `xgot`; many tests compare defaults against explicit enable/disable flags.
- Dependencies: `-fintegrated-as` and `FileCheck`; several cases compare generic, MTI, and IMG triples to validate shared vs toolchain-specific defaults.
- Integration role: serves as the main contract for how Clang converts MIPS frontend flags into `-cc1as` `-target-abi` and `-target-feature` arguments.
- Risks: one explicit FIXME notes known mismatch around default ABI selection for `mips64-linux-gnu -mips64`; many defaults are encoded textually, so backend feature naming changes would break numerous checks.
- Study notes: an important subtlety is implicit FPXX suppression under `-msoft-float` or `-msingle-float`, unless the user explicitly requests `-mfpxx`; the test also shows `+nooddspreg` travels with FPXX.
