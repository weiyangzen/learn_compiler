# Research: sources/linux/tools/verification/rvgen/rvgen/ltl2k.py

## Purpose
Implements the LTL-to-kernel-monitor rvgen backend by converting the Buchi automaton from `ltl2ba.py` into C code used by Linux runtime verification.

## Important APIs/data structures
`ltl2k` subclasses `generator.Monitor`; helpers include `line_len()`, `break_long_line()`, `build_condition_string()`, and `abbreviate_atoms()`. Methods emit atom/state enums, atom names, start-state setup, transition logic, and tracepoint skeletons.

Observed top-level signals: `def line_len(line: str) -> int:`, `def break_long_line(line: str, indent='') -> list[str]:`, `def build_condition_string(node: ltl2ba.GraphNode):`, `def abbreviate_atoms(atoms: list[str]) -> list[str]:`, `def shorten(s: str) -> str:`, `def find_share_length(atom: str) -> int:`, `class ltl2k(generator.Monitor):`, `def __init__(self, file_path, MonitorType, extra_params={}):`, `from pathlib import Path`, `from . import generator`, `from . import ltl2ba`, `from .automata import AutomataError`.

## Control flow
The constructor enforces `per_task`, parses the LTL file into atoms/automaton, chooses a model name, then `fill_model_h()` assembles C code. `fill_main_c()` injects atom initialization into the template.

## Dependencies
Depends on `pathlib`, local `generator`, `ltl2ba`, `AutomataError`, and the `templates/ltl2k` files.

## Integration points
Used by rvgen command-line plumbing to generate monitor source for `kernel/trace/rv/monitors/<model>` and associated Kconfig/trace headers.

## Risks
Generated tracepoint handlers are skeletons containing `XXX` and placeholder `true/false` updates. Only `per_task` monitors are supported, and the detach helper refers to a sample handler name that must be corrected by the generated monitor author.

## Test/build signals
Validate by generating from a simple LTL spec and building the generated monitor after replacing tracepoint skeletons with real handlers.
