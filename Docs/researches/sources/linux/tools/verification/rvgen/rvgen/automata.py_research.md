# Research: sources/linux/tools/verification/rvgen/rvgen/automata.py

## Purpose

`automata.py` parses DOT-format deterministic or hybrid automata into structured states, events, transition matrices, environment variables, and constraints for RV code generation.

## Important APIs/Data Structures

`Automata`, `AutomataError`, `_StateConstraintKey`, and `_EventConstraintKey` are the important classes. Public methods include `is_start_event()`, `is_start_run_event()`, `is_hybrid_automata()`, and `is_event_constraint()`.

## Control Flow

Construction validates the DOT file, extracts model name, states/final states/initial state, events and environment variables, creates a state-by-event transition matrix, records constraints, and precomputes start-event properties.

## Dependencies

It depends on Python `ntpath`, `re`, typing iterators, and itertools slicing. It expects DOT files in the specific `digraph state_automaton` style used by kernel RV docs.

## Integration Points

`dot2c.py` and `dot2k.py` inherit from `Automata` to generate C and kernel monitor code.

## Risks

Parsing is text-based and assumes formatting conventions such as `{node` markers and label positions. Hybrid constraints support only limited rule/reset forms.

## Test/Build Signals

Success is a populated automaton object; malformed input raises `AutomataError` with a targeted validation message.
