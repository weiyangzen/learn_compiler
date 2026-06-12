# Research: sources/linux/tools/verification/rvgen/rvgen/ltl2ba.py

## Purpose
Parses linear temporal logic specifications and converts them into a Buchi automaton graph for runtime-verification monitor generation.

## Important APIs/data structures
PLY lexer/parser token definitions, `GraphNode`, `ASTNode`, binary/unary operator classes, `parse_ltl()`, and `create_graph()` are the key APIs. Operator classes implement normalization, negation, temporal detection, and graph expansion rules.

Observed top-level signals: `def t_error(t):`, `class GraphNode:`, `def __init__(self, incoming: set['GraphNode'], new, old, _next):`, `def expand(self, node_set):`, `def __lt__(self, other):`, `class ASTNode:`, `def __init__(self, op):`, `def __hash__(self):`, `from ply.lex import lex`, `from ply.yacc import yacc`, `from .automata import AutomataError`.

## Control flow
Input must define `RULE = <LTL spec>` plus optional named subexpressions. The parser builds an AST, substitutes named expressions, normalizes temporal sugar, expands nodes on the fly, marks initial/outgoing edges, and derives non-temporal labels for transitions.

## Dependencies
Depends on `ply.lex`, `ply.yacc`, and local `AutomataError`. It feeds automata data to `ltl2k.py`.

## Integration points
`ltl2k.create_graph()` consumes returned atoms, graph nodes, and AST nodes to emit C enums and transition functions.

## Risks
The grammar is intentionally small and mutates AST nodes during normalization/negation, so shared nodes can be surprising. Parser ambiguity or unsupported syntax reports as `AutomataError`; formula size can expand state counts quickly.

## Test/build signals
Exercise with a minimal `RULE = always (A imply eventually B)` file and inspect returned atom names, initial nodes, outgoing edges, and generated labels.
