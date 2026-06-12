# Research: sources/gperf/src/options.h

## Purpose
`options.h` defines gperf's command-line option model. It centralizes boolean feature flags in `Option_Type` and exposes the `Options` class interface used by the rest of the generator to read parsed settings, generated symbol names, hash-tuning parameters, file names, and user-specified key positions.

## Important APIs/data structures
- `enum Option_Type`: bitmask values for input interpretation, output language, codegen details, algorithm choices, and debug behavior.
- `class Options`: main state container for parsed configuration.
- `Options::parse_options(int argc, char *argv[])`: fills the object from CLI input.
- `Options::print_options() const`: emits a reproducible comment block into generated output.
- `Options::operator[](Option_Type) const` and `set(Option_Type)`: bitflag accessors.
- Name/tuning getters and setters such as `get_function_name()`, `get_hash_name()`, `get_total_switches()`, `get_size_multiple()`, `get_key_positions()`.
- `Positions _key_positions`: embeds the selected or user-provided key-byte set from `positions.h`.
- Global declaration `extern Options option`: exposes one process-wide configuration object.

## Control flow
This header is declarative. Runtime flow starts elsewhere by constructing the global `option` object, calling `parse_options`, then reading settings through accessors during search and output phases. Setter methods are designed as "set if default/not already set" hooks so parser code and later pipeline stages can layer defaults and user overrides predictably.

## Dependencies
- Standard C `FILE` from `<stdio.h>` for usage-printing declarations.
- `positions.h` for the `Positions` type stored in `_key_positions`.
- Optional inline implementations from `options.icc` when `__OPTIMIZE__` is defined.

## Integration points
- `options.cc` provides the implementation and instantiates the global `option`.
- `search.cc` reads algorithmic flags such as `POSITIONS`, `DUP`, `NOLENGTH`, `RANDOM`, `SEVENBIT`, and tuning knobs.
- `output.cc` reads language/codegen flags and generated symbol names to emit C/C++ code.
- `version.cc` is referenced indirectly through `options.cc` for `--version` reporting.

## Risks
- The class is effectively global mutable state through `extern Options option`, so sequencing matters and concurrent use would be unsafe.
- Bitmask growth is bounded by `int _option_word`; adding too many flags would eventually stress that representation.
- Many setters preserve the first non-default value, so callers that assume later overrides will win can silently fail.
- The API exposes raw `const char *` pointers for names and delimiters, so lifetime assumptions depend on argv/static storage discipline.

## Test/build signals
- Inclusion of `options.icc` under `__OPTIMIZE__` indicates dual inline/non-inline build paths that should both compile.
- The header suggests testing should cover: CLI parsing into bitflags, default naming behavior, language selection, and propagation of `Positions`.
- Since this file only declares interfaces, build signal is mainly successful inclusion from `options.cc`, `search.cc`, and `output.cc`.
