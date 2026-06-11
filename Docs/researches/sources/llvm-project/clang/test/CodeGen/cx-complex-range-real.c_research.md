# Research: sources/llvm-project/clang/test/CodeGen/cx-complex-range-real.c

Source group: `group-005765-fa71c2042a83`
Grouped report: `Docs/researches/groups/group-005765-fa71c2042a83_research.md`

## `sources/llvm-project/clang/test/CodeGen/cx-complex-range-real.c`
- **Purpose:** LLVM/Clang `CodeGen` regression test for complex-arithmetic code generation when one operand is real. It validates how `-complex-range` modes (`FULL`, `IMPRVD`, `PRMTD`) and strict FP flags alter emitted LLVM IR after `opt -passes=sroa`.

- **Important symbols/configuration:**
  - `RUN:` lines compile the same source under four modes:
    - default `FULL`
    - `-complex-range=improved`
    - `-complex-range=promoted`
    - promoted + strict FP (`-ffp-contract=off -frounding-math -ffp-exception-behavior=strict`)
  - `FileCheck` prefixes map expected IR per mode: `FULL`, `IMPRVD`, `PRMTD`, `PRMTD_STRICT`.
  - Test functions cover multiply/divide and compound-assign variants across `_Complex float`, `_Complex double`, `_Complex long double`, plus mixed-width `divbd(double, _Complex double) -> _Complex float`.

- **Dependencies visible in the file:**
  - Frontend driver behavior: `%clang_cc1`
  - IR cleanup canonicalization: `opt -passes=sroa`
  - LLVM strict FP intrinsics: `llvm.experimental.constrained.{fmul,fdiv,fadd,fsub,fpext,fptrunc}`
  - Runtime complex helper in one mode: `__divdc3`
  - LLVM math intrinsic in improved division: `llvm.fabs.f64`

- **Integration role:**
  - Guards Clang’s lowering of C complex-real arithmetic against regressions in:
    - ABI shape
    - selection between scalarized inline math vs runtime helper
    - strict-FP intrinsic emission
    - semantics of `-complex-range` strategies
  - Useful as a narrow oracle for backend-visible differences without relying on optimization beyond SROA.

- **What the checks show:**
  - `mulaf`, `mulassignf`, `mulbf`, `divf`, `divassignf`, `divd`, `divassignd`, `divld`, `divassignld` all scalarize into independent real/imag `fmul` or `fdiv`; `FULL`, `IMPRVD`, and `PRMTD` are identical here.
  - Under strict FP, those same operations switch from plain `fmul`/`fdiv` to constrained intrinsics, preserving dynamic rounding and strict exception behavior.
  - `divbd` is the interesting differentiator:
    - `FULL`: calls `__divdc3` and truncates the `double` result parts to `float`.
    - `IMPRVD`: emits an inline branch on `fabs(real(rhs)) > fabs(imag(rhs))`, then performs the two-case stable complex division algorithm directly in `double`.
    - `PRMTD`: promotes operands to `x86_fp80`, computes numerator/denominator inline, then truncates back to `double` and finally `float`.
    - `PRMTD_STRICT`: same promoted algorithm, but every cast/op is a constrained intrinsic.

- **ABI/binary-tooling notes:**
  - `_Complex float` values are lowered as `<2 x float>` for by-value args/returns, but compound assignments operate through `{ float, float }` in memory.
  - `_Complex double` by-value return is `{ double, double }`; some signatures split complex args into separate scalar doubles.
  - `_Complex long double` uses `{ x86_fp80, x86_fp80 }`, with byval pointer passing and `align 16`, which is ABI-relevant on x86_64.
  - The test is therefore useful for anyone studying Clang’s target ABI lowering of C complex types, not just arithmetic expansion.

- **Risks/regression surface:**
  - This file is tightly coupled to exact IR spelling after SROA; harmless lowering refactors can break checks.
  - `divbd` is especially sensitive because it exercises three distinct implementation strategies and mixed-precision truncation.
  - Strict-FP expectations depend on constrained intrinsic selection, so changes in FP exception/rounding plumbing will surface here quickly.
  - ABI expectations for `_Complex long double` and vector-vs-aggregate lowering are target-specific; this test assumes x86_64 conventions from the `RUN:` triples.

- **Study notes:**
  - Read this as a matrix: same source-level operation, different backend policies.
  - The fastest way to understand `-complex-range` from this file is to compare only `divbd`; most other functions intentionally prove that the modes collapse to the same code for simple real-scalar component-wise math.
  - Compound-assignment cases (`*a *= b`, `*a /= b`) are useful for seeing lvalue lowering and memory layout, while pure-return cases are better for ABI return conventions.
