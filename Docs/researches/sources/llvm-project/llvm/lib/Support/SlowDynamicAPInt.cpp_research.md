# Research: sources/llvm-project/llvm/lib/Support/SlowDynamicAPInt.cpp

Source group: `group-006389-6ea5993a0c73`
Grouped report: `Docs/researches/groups/group-006389-6ea5993a0c73_research.md`

## `sources/llvm-project/llvm/lib/Support/SlowDynamicAPInt.cpp`
- Implements a signed arbitrary-width integer wrapper over `APInt`, with convenience `int64_t` constructors/operators and out-of-line arithmetic/comparison logic.
- Integration revolves around `runOpWithExpandOnOverflow`, which sign-extends both operands to the max width and doubles width on overflow for `+`, `-`, `*`, and `/`; helpers include `abs`, `ceilDiv`, `floorDiv`, `mod`, `gcd`, and `lcm`.
- Risks/study notes: this is correctness-first and allocation-heavy compared with fixed-width math; signed semantics depend on repeated sign extension, and some domain constraints (`mod` requires positive divisor) are assert-only.
