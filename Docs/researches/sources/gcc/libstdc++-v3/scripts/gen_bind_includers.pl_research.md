# Research: sources/gcc/libstdc++-v3/scripts/gen_bind_includers.pl

## Purpose
Generates repeated preprocessor include blocks for bind-related templates, parameterized by argument count.

## Important APIs/Data Structures
- Input: maximum arity from `@ARGV`.
- Accumulated strings: `$template_params`, `$template_args`, `$params`, and `$args`.
- Generated macro set: `_GLIBCXX_BIND_NUM_ARGS`, `_GLIBCXX_BIND_TEMPLATE_PARAMS`, `_GLIBCXX_BIND_TEMPLATE_ARGS`, `_GLIBCXX_BIND_PARAMS`, `_GLIBCXX_BIND_ARGS`, plus `_GLIBCXX_BIND_COMMA`.

## Control Flow
Starting from a one-argument seed, the script iterates from arity 2 through the requested maximum. On each iteration it appends one more template parameter, function parameter, and argument name to the running strings, prints a block of `#define`s, includes `_GLIBCXX_BIND_REPEAT_HEADER`, and then prints matching `#undef`s before moving to the next arity.

## Dependencies
Requires Perl only. It emits C preprocessor text to standard output rather than touching files directly.

## Integration Points
The output is intended to be redirected into generated libstdc++ headers or include fragments that rely on `_GLIBCXX_BIND_REPEAT_HEADER` and the associated bind macros.

## Risks
The generator assumes a very specific macro protocol in the included repeat header. Since state is accumulated incrementally, any naming mismatch in the consuming header propagates across every generated arity.

## Test/Build Signals
The visible signal is the emitted sequence of `#define`/`#include`/`#undef` blocks for each arity. Successful downstream preprocessing is the real verification path.
