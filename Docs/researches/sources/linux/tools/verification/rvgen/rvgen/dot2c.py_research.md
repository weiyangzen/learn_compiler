# Research: sources/linux/tools/verification/rvgen/rvgen/dot2c.py

## Purpose

`dot2c.py` converts a parsed DOT automaton into a C representation suitable for RV monitor logic.

## Important APIs/Data Structures

`Dot2c` extends `Automata` and provides code-generation helpers for enum/state/event definitions, transition functions, and minimum integer type selection.

## Control Flow

The class uses automaton state/event lists and transition matrix to generate C enums, string tables, final-state checks, start-event handling, and transition lookup code.

## Dependencies

It depends on `Automata` parsing results and Python string/list manipulation. Generated code assumes C enum and array patterns used by RV templates.

## Integration Points

`dot2k.py` inherits from `Dot2c` to embed generated automaton code into kernel monitor templates.

## Risks

Generated C depends on valid state/event identifiers after DOT parsing. Large automata require appropriate minimum integer type selection and array sizing.

## Test/Build Signals

Generation success is syntactically plausible C fragments and downstream monitor builds with the produced code.
