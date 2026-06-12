# Research: sources/linux/tools/verification/rvgen/rvgen/dot2k.py

## Purpose

`dot2k.py` generates kernel RV monitor source from deterministic or hybrid automata parsed from DOT files.

## Important APIs/Data Structures

`dot2k` combines `Monitor` and `Dot2c`; `da2k` enforces deterministic automata and `ha2k` enforces hybrid automata. Hybrid generation adds guard, invariant, timer, and environment helper generation.

## Control Flow

The base generator fills monitor templates with automaton-derived enums, transition code, monitor class/type, tracepoint names, and event lists. `ha2k` parses constraints into guards/invariants, generates validation/setup functions, and emits placeholder helpers for environment variables, constants, parameters, and functions.

## Dependencies

It depends on `collections.deque`, `AutomataError`, `Dot2c`, `Monitor`, and kernel RV templates for deterministic and hybrid monitors.

## Integration Points

`__main__.py` selects `da2k` or `ha2k` for `rvgen monitor`; generated code is meant to be patched into kernel RV Kconfig/Makefile and monitor registries.

## Risks

Hybrid constraint parsing is strict: clocks with units require storage, state constraints must be timer-style expirations, and unknown expressions raise `AutomataError`. Generated placeholders require human completion before production use.

## Test/Build Signals

Successful generation creates monitor files; downstream signals are kernel build success and runtime RV monitor behavior with correct tracepoints and transition validation.
