# Research: sources/gcc/libstdc++-v3/scripts/gen_includers2.pl

## Purpose
Generates bind-related includer macro blocks, functionally matching `gen_bind_includers.pl` in this snapshot.

## Important APIs/Data Structures
- Input: maximum arity from `@ARGV`.
- Accumulated strings: `$template_params`, `$template_args`, `$params`, and `$args`.
- Generated macros: `_GLIBCXX_BIND_NUM_ARGS`, `_GLIBCXX_BIND_COMMA`, `_GLIBCXX_BIND_TEMPLATE_PARAMS`, `_GLIBCXX_BIND_TEMPLATE_ARGS`, `_GLIBCXX_BIND_PARAMS`, and `_GLIBCXX_BIND_ARGS`.

## Control Flow
The script seeds one-argument forms, then loops from arity 2 to the requested maximum. Each iteration appends one argument slot to the accumulated strings, prints a block of bind macros followed by `_GLIBCXX_BIND_REPEAT_HEADER`, then undefines those macros before continuing.

## Dependencies
Requires Perl and a consumer that defines `_GLIBCXX_BIND_REPEAT_HEADER`.

## Integration Points
Its emitted text is intended for generated libstdc++ include fragments that need repeated bind-template expansions. In this tree it appears to be a near-duplicate generator kept as a separate script entry point.

## Risks
The duplication with `gen_bind_includers.pl` is itself a maintenance risk, because future edits can diverge the two scripts unintentionally. Like the sibling script, correctness depends on external macro protocol rather than local validation.

## Test/Build Signals
The output is the repeated macro/include blocks printed to stdout. Downstream preprocessing success is the only meaningful validation signal in this file alone.
