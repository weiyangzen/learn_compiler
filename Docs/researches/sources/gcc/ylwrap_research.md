# Research: sources/gcc/ylwrap

**Purpose**

- Wraps lex/yacc/bison-style generators so their conventional outputs can be renamed to project-specific filenames without needless rebuild churn.
- Also rewrites `#line` references and header guards to match the renamed outputs.

**Important APIs/data structures**

- Utility helpers: `get_dirname`, `guard`, and `quote_for_sed`.
- Interface shape: `ylwrap [--basedir DIR] INPUT [OUTPUT DESIRED]... -- PROGRAM [ARGS...]`.
- Internal rewrite programs: `sed_fix_filenames` and `sed_fix_header_guards`.

**Control flow**

- Parses help/version and optional `--basedir`, then records the input file and a list of output-name remappings.
- Converts relative input/program paths to absolute paths where needed.
- Runs the generator inside a private temporary directory.
- For each generated file, computes its desired destination name, rewrites `#line` directives, include references, and header guards via `sed`, then only updates non-parser outputs when contents changed.
- Treats missing non-parser outputs as acceptable, which supports generator modes where headers are optional.

**Dependencies**

- Requires shell plus `sed`, `cmp`, `mv`, and the underlying parser/lexer generator.
- Heavily associated with Automake-generated yacc/lex rules.

**Integration points**

- Bridges generic yacc/lex generator naming conventions and project-local build-rule expectations.
- Prevents unnecessary recompilation by preserving unchanged headers.

**Risks**

- Filename/header-guard rewriting is text-based and assumes generated output follows expected patterns.
- Temporary-directory handling is robust but still shell-driven; whitespace-heavy filenames remain risky.

**Test/build signals**

- Prints `updating <file>` or `<file> is unchanged` for non-parser outputs.
- Correct behavior appears as renamed/generated parser artifacts with stable timestamps when contents do not change.
