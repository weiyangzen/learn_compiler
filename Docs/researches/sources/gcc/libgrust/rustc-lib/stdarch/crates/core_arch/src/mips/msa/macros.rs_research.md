# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/mips/msa/macros.rs

## Purpose
This file provides a set of `macro_rules!` helpers that normalize runtime-looking integer expressions into one of the constant immediate forms accepted by MIPS MSA intrinsics. The macros let higher-level intrinsic wrappers accept an expression, mask it into the hardware-supported bit width, and then re-invoke a caller-supplied expansion macro with a literal token so Rust/LLVM can select the correct builtin form.

## Important APIs/data structures
The file defines eleven macros: `constify_imm_s13`, `constify_imm_s12`, `constify_imm_s11`, `constify_imm_s10`, `constify_imm6`, `constify_imm5`, `constify_imm_s5`, `constify_imm4`, `constify_imm3`, `constify_imm2`, and `constify_imm1`.

Each macro has the same API shape:

```rust
macro_rules! constify_... {
    ($imm:expr, $expand:ident) => { /* masked match -> $expand!(literal) */ };
}
```

The effective data structure is a generated match table. Each table enumerates every representable immediate for a particular encoding class:

- `constify_imm_s13`: signed 13-bit immediates with 8-byte granularity, logical range `-4096..=4088`
- `constify_imm_s12`: signed 12-bit immediates with 4-byte granularity, range `-2048..=2044`
- `constify_imm_s11`: signed 11-bit immediates with 2-byte granularity, range `-1024..=1022`
- `constify_imm_s10`: signed 10-bit immediates with unit granularity, range `-512..=511`
- `constify_imm6`, `constify_imm5`, `constify_imm4`, `constify_imm3`, `constify_imm2`, `constify_imm1`: unsigned immediates for progressively smaller widths
- `constify_imm_s5`: signed 5-bit immediates, range `-16..=-1` plus `0..=14`, with the default branch covering `15`

`#[allow(overflowing_literals)]` is used in every macro because the tables intentionally reinterpret masked values as signed encodings.

## Control flow
Control flow is entirely macro expansion followed by a `match` on a masked expression:

1. The caller passes an expression and an expansion macro identifier.
2. The macro masks the expression to the bit width used by the instruction encoding.
3. A `match` maps that masked value to one explicit literal arm.
4. The selected arm invokes `$expand!(...)` with the canonical immediate literal.

For signed encodings, high masked values are translated back into negative literals through two's-complement decoding. For example, `constify_imm_s10` maps `512..=1023` to `-512..=-1`. For most unsigned forms, the final wildcard arm collapses any remaining masked value to the maximum representable literal, which is equivalent to the last unlisted case after masking.

## Dependencies
This file is self-contained and has no `use` imports. Its only dependencies are:

- Rust `macro_rules!` expansion semantics
- downstream caller macros that accept a single literal argument
- the MIPS MSA intrinsic modules that include and invoke these helpers

The file is a local utility module rather than a standalone runtime component.

## Integration points
The integration boundary is macro-based. Other MIPS/MSA source files can invoke these helpers to convert user-facing immediate arguments into literal-token invocations required by backend intrinsics. This is especially relevant for stdarch-style wrappers around target-specific LLVM intrinsics, where the backend often requires compile-time constants instead of arbitrary integers.

The naming and range comments indicate these macros are aligned to specific MSA instruction operand classes, so any change here affects all wrappers that rely on those encoding assumptions.

## Risks
The file is large and mechanically repetitive, which makes silent table-generation mistakes plausible. There are visible anomalies in `constify_imm_s13`: the table includes out-of-sequence entries such as `3700 => $expand!(3700)` and `7700 => $expand!(-392)` where neighboring arms advance in 8-byte increments. Because the macro is pure dispatch logic, one bad arm can miscompile a specific immediate without producing a type error.

The wildcard branches also encode semantics implicitly. They are correct only if the preceding exhaustive arms and the bitmasking logic remain aligned. A future manual edit could easily break signed wraparound behavior or endpoint handling.

Another risk is weak discoverability: callers see a simple macro API, but the accepted ranges and scaling factors are encoded in comments and huge match tables rather than in a smaller derivation.

## Test/build signals
This file contains no direct tests, assertions, or compile-fail harnesses. The main build signal is whether downstream MSA wrappers compile successfully when they require constant immediates. Because the macros expand at compile time, regressions are more likely to appear as:

- backend rejection of a non-constant immediate if a wrapper stops using the macro correctly
- semantic miscompilation for specific immediate values if a match arm is wrong
- documentation drift if the range comments no longer match the generated tables

The visible table anomalies suggest this file would benefit from targeted compile-time tests that instantiate each macro near encoding boundaries and spot-check selected wrapped values.
