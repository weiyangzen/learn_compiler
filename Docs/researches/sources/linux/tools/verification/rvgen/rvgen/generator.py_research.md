# Research: sources/linux/tools/verification/rvgen/rvgen/generator.py

## Purpose
Defines the base runtime-verification monitor generator used by rvgen backends. It reads monitor templates, substitutes model placeholders, optionally patches the kernel runtime-verification directory, and emits monitor C/header/Kconfig files.

## Important APIs/data structures
`RVGenerator` owns template lookup, Kconfig/main C expansion, kernel-tree patching, output directory creation, and parent-monitor handling. `Monitor` extends it with trace header generation and monitor-class placeholder replacement.

Observed top-level signals: `class RVGenerator:`, `def __init__(self, extra_params={}):`, `def __fill_rv_kernel_dir(self):`, `def _read_file(self, path):`, `def _read_template_file(self, file):`, `def fill_parent(self):`, `def fill_include_parent(self):`, `def fill_tracepoint_handlers_skel(self):`, `import platform`, `import os`.

## Control flow
Construction resolves the template directory, reads `main.c` and `Kconfig`, and optionally finds the kernel `kernel/trace/rv` directory. `print_files()` creates the monitor directory, writes generated C/header/Kconfig files, and `Monitor.print_files()` adds `<model>_trace.h`.

## Dependencies
Uses `os` and `platform`; all generated content comes from rvgen templates and optional kernel `rv_trace.h`, `Kconfig`, and `Makefile` patch markers.

## Integration points
Backend generators such as `ltl2k` subclass `Monitor` and override placeholder methods for states, monitor class IDs, tracepoint handlers, and model headers.

## Risks
Template placeholders are replaced by string substitution, so misspelled markers silently survive in generated code. `auto_patch` writes directly into a kernel tree and depends on marker comments being present.

## Test/build signals
A useful check is running an rvgen backend on a small model and verifying the generated monitor directory contains `.c`, `.h`, `_trace.h`, and `Kconfig` with no `%%...%%` placeholders.
