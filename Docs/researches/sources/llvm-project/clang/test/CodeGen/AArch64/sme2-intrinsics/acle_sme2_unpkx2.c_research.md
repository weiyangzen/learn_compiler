# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_unpkx2.c

Source group: `group-005119-10c5050d2673`
Grouped report: `Docs/researches/groups/group-005119-10c5050d2673_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_unpkx2.c`
Purpose: checks `svunpk_*_x2` widening unpack operations from one vector into a 2-tuple of wider vectors.

Important symbols/config:
- `#include <arm_sme.h>`, overloaded/non-overloaded naming via a 2-argument `SVE_ACLE_FUNC`.
- Positive IR runs require `+sme +sme2`; there are also assembly runs, including one with a suspicious `-target-feature` line that appears malformed in isolation.
- Signed and unsigned widening chains covered:
  - `i8 -> i16`
  - `i16 -> i32`
  - `i32 -> i64`
- IR maps to `@llvm.aarch64.sve.{s,u}unpk.x2.*`.

Dependencies/integration role:
- Tests tuple result ABI formation for widening unpack operations.
- Ensures Clang chooses signed vs unsigned unpk intrinsics purely from source type.

Risks/study notes:
- No floating or ZA-touching behavior here; this is pure tuple/vector lowering.
- The malformed-looking assembly `RUN` line may deserve attention during maintenance, but the visible intent is simple feature coverage.
