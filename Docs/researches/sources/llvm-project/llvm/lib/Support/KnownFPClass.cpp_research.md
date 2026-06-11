# Research: sources/llvm-project/llvm/lib/Support/KnownFPClass.cpp

Source group: `group-006387-4405701fe0bf`
Grouped report: `Docs/researches/groups/group-006387-4405701fe0bf_research.md`

## `sources/llvm-project/llvm/lib/Support/KnownFPClass.cpp`
- Purpose/integration: floating-point analogue of `KnownBits`, propagating sets of possible IEEE classes and sign information through FP operations.
- Key symbols/deps/risks/study notes: constructors and helpers track `KnownFPClasses` plus optional `SignBit`; functions model denormal modes, min/max-like ops, canonicalization, bitcasts from `KnownBits`, arithmetic (`fadd/fmul/fdiv/fma`), transcendental/category operations (`exp/log/sqrt/sin/...`), conversions, and `powi`/`ldexp`/`frexp_mant`. This is semantics-heavy code: denormal flushing (`DenormalMode`), NaN quieting/sign rules, and “logical zero” distinctions are the main risk areas, especially because conservative vs aggressive class elimination directly affects optimizer legality.
