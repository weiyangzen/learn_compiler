# Research: sources/gcc/libgfortran/regenerate.sh

## Purpose
- Orchestrates libgfortran source regeneration, primarily by running GNU m4 over template files and checking that all expected generated outputs exist.

## Important APIs/Data Structures
- Detects a GNU m4 executable via `$M4` or common binary names.
- Contains a long generated-file manifest covering intrinsic implementations under `generated/`.
- Ends with a consistency check that every generated file named in `Makefile.am` exists on disk.

## Control Flow
- Verifies GNU m4 availability and that it is being run from the libgfortran source directory.
- Iterates through many hard-coded generation commands to produce C and Fortran outputs from the m4 templates and related scripts.
- Performs a final manifest check against `Makefile.am` and reports missing generated files.

## Dependencies
- Depends on GNU m4, the local directory layout, shell utilities such as `grep`, `tr`, and `test`, and the full set of generation templates/scripts in libgfortran.
- Implicitly depends on configuration headers and type-generation scripts used by some generated targets.

## Integration Points
- This is the top-level driver tying together the `m4/*.m4` templates, `mk-*.sh` scripts, and the `generated/` subtree.
- It is the practical entry point for refreshing generated intrinsic sources after template edits.

## Risks
- The file is large and manifest-driven, so it can drift from `Makefile.am` or the actual template set.
- Because generation commands are embedded directly, partial failures can leave a mixed old/new generated tree.
- The script assumes GNU m4 semantics specifically; other m4 implementations are rejected.

## Test/Build Signals
- A clean run with no missing-file messages is the main regeneration signal.
- The final `Makefile.am` existence check is a valuable integrity guard against stale manifests or incomplete generation.
