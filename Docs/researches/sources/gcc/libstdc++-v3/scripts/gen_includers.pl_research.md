# Research: sources/gcc/libstdc++-v3/scripts/gen_includers.pl

## Purpose
Generates a large family of repeated macro blocks used to instantiate tuple, bind, and related template boilerplate across increasing arities.

## Important APIs/Data Structures
- Input: maximum arity from `@ARGV`.
- Extensive accumulated string state including template parameter lists, argument lists, shifted variants, bind-member declarations, tuple-copy/assignment fragments, reference-wrapper forms, and null-class defaults.
- Generated macros such as `_GLIBCXX_NUM_ARGS`, `_GLIBCXX_TEMPLATE_PARAMS`, `_GLIBCXX_ARGS_SHIFTED`, `_GLIBCXX_BIND_MEMBERS`, `_GLIBCXX_BIND_V_TEMPLATE_ARGS(_CV)`, `_GLIBCXX_TUPLE_ADD_CREF`, and `_GLIBCXX_T_NUM_ARGS_PLUS_1`.

## Control Flow
The script seeds all macro fragments for arity 1, then for each larger arity updates every accumulated fragment, emits a full define/include/undef block around `_GLIBCXX_REPEAT_HEADER`, and marks the final iteration with `_GLIBCXX_LAST_INCLUDE`. After the loop, it emits fallback macros describing the complete tuple parameter list if they were not already defined.

## Dependencies
Requires Perl and a consuming header that defines `_GLIBCXX_REPEAT_HEADER` and understands the emitted macro contract.

## Integration Points
This generator is part of libstdc++'s historical metaprogramming infrastructure for arity-based template expansion. The emitted macros feed headers implementing tuple, bind, and reference-wrapper utilities without hand-writing every arity specialization.

## Risks
The script is dense and mutation-heavy: every iteration updates many parallel string fragments, so off-by-one or naming mistakes can poison all generated output. It also encodes legacy template-expansion techniques that are difficult to audit compared to modern variadic-template code.

## Test/Build Signals
The emitted preprocessor blocks and the final `_GLIBCXX_TUPLE_ALL_TEMPLATE_*` macros are the main output signals. Any breakage typically appears later as preprocessing or template-compilation failures in consumers.
