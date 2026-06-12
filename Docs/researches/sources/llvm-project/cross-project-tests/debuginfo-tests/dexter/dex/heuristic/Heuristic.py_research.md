# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/heuristic/Heuristic.py

## Purpose
Python support module in this debug-info test subset. Module documentation begins: Calculate a 'score' based on some dextIR..

## Important APIs/Data Structures
- class PenaltyLineRanges at line 109; key methods: __init__, add_step, __str__.
- class Heuristic extends object at line 135; key methods: __init__, _calculate_expect_watch_penalties, penalty, max_penalty, score, summary_string, verbose_output, resolved_addresses.
- function add_heuristic_tool_arguments(parser) at line 26.
- module-level data/constants: PenaltyCommand, PenaltyInstance.

## Control Flow
- Import-time class definitions establish the object model; runtime behavior enters through instantiated methods rather than top-level execution.
- Top-level helper functions provide reusable operations called by tools, adapters, or tests.
- Notable call sites include: namedtuple, add_argument, max, defaultdict, getattr, format, items, min, sum, sorted.

## Dependencies
- imports collections (defaultdict, namedtuple, Counter)
- imports difflib
- imports os
- imports itertools (groupby)
- imports dex.command.StepValueInfo (StepValueInfo)
- imports dex.command.commands.DexExpectWatchBase (format_address)

## Integration Points
- Connects to Dexter package modules: dex.command.StepValueInfo, dex.command.commands.DexExpectWatchBase.

## Risks
- Main risk is API drift with neighboring Dexter modules because this file is small but imported by package-level code.

## Test/Build Signals
- No embedded lit RUN directives; validation is by import and higher-level Dexter tool tests.
