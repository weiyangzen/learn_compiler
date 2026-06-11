# Research: sources/llvm-project/llvm/lib/Support/BranchProbability.cpp

Source group: `group-006385-95b9accc4521`
Grouped report: `Docs/researches/groups/group-006385-95b9accc4521_research.md`

## `sources/llvm-project/llvm/lib/Support/BranchProbability.cpp`
- Purpose: implements normalized branch probability storage, formatting, scaling, and exponentiation.
- Important symbols/config: printable `N/D` representation with percent, constructors from integer and `double`, `getBranchProbability` overloads, internal templated `scale<ConstD>`, `scale`, `scaleByInverse`, `pow`.
- Dependencies: `format`, debug support, `<cmath>` for rounding.
- Integration role: central probability primitive used by CFG analyses and frequency computations.
- Risks: `scale()` saturates overflow to `UINT64_MAX`; probabilities are stored against fixed denominator `D`, so construction may round. `pow()` is linear in exponent.
- Study notes: the custom scaling routine avoids 128-bit arithmetic by splitting the 64-bit multiplicand into 32-bit pieces.
