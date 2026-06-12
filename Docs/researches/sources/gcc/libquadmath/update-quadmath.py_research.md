# Research: sources/gcc/libquadmath/update-quadmath.py

## Purpose
Automates refreshing libquadmath math sources from glibc float128/long-double sources by applying a large regex-based translation layer.

## Important APIs/data structures
- `replace_in_file(repl_map, extra_map, src, dest)`: reads a source file, applies regex substitutions, writes the translated result.
- `update_sources(glibc_srcdir, quadmath_srcdir)`: builds substitution maps and copies many glibc source files into the libquadmath tree.
- `main()`: argparse CLI wrapper.
- Data structures:
  - `repl_map`
  - `repl_names`
  - `extra_maps`
  - mapping tables `ldbl_files` and `template_files`

## Control flow
- Reads glibc `float128_private.h` to derive a baseline macro/name rewrite map from glibc float128 internals to libquadmath names.
- Augments that map with manual substitutions for type names, classification macros, comparison builtins, literal forms, alias-removal, include collapsing, and errno handling.
- Defines per-destination `extra_maps` for files requiring additional injected wrappers or header fixes.
- Iterates over selected glibc `ldbl-128` and template source files, applying replacements and writing translated outputs into the target libquadmath `math` directory.

## Dependencies
- Python 3 standard library: `argparse`, `collections.defaultdict`, `os.path`, `re`.
- External inputs: a glibc source tree and a libquadmath source tree.

## Integration points
- This is a maintenance tool, not part of runtime libquadmath behavior.
- Its outputs feed the libquadmath `math` implementation files that depend on `quadmath-imp.h` and the naming conventions documented here.

## Risks
- Regex-based source translation is brittle; upstream glibc formatting or naming changes can silently produce malformed outputs.
- The mapping tables are hand-maintained and incomplete by design; adding new glibc sources requires explicit updates.
- Because includes are collapsed aggressively, missing `extra_maps` can leave generated files uncompilable.

## Test/build signals
- Practical validation is running the script and successfully rebuilding libquadmath.
- Diffs of generated math sources against expectations are an important maintenance signal because many replacements are textual rather than semantic.
