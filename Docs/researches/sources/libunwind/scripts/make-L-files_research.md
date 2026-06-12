# Research: sources/libunwind/scripts/make-L-files

## Purpose
This shell helper generates `L*` local-only wrapper files from `G*` implementation files. It exists to keep local-only variants mechanically derived instead of hand-maintained.

## Important APIs/Data Structures
- Shell variables `cwd`, `dir`, and `local_only_test` control generation behavior.
- `expr` derives the `L` filename and extension from each `G*.c`, `G*.cxx`, or `G*.S` input.
- The emitted wrapper body defines `UNW_LOCAL_ONLY`, optionally includes `<libunwind.h>`, and conditionally includes the original `G*` source file.

## Control Flow
The script checks whether it is running under `tests` to decide if local-only guarding should be relaxed, iterates over matching `G*` files, computes the destination name and extension, chooses whether a public header include is needed, and writes the wrapper file body with a here-string passed through `echo -e`.

## Dependencies
- Depends on a POSIX shell, `ls`, `expr`, and `echo -e` semantics.
- Optionally invokes `bk edit` before overwriting a destination file, which reflects older BitKeeper-oriented workflows.
- Direct includes in the file: `\"$gname\"\n\`.

## Integration Points
- The generated files are exactly the `L*` wrappers present throughout the architecture directories in this subset.
- Build metadata in `src/CMakeLists.txt` and `src/Makefile.am` lists those wrappers as local-only sources.

## Risks
- Portability is not perfect: `echo -e`, backquoted `ls`, and the optional `bk` command are all environment-sensitive.
- The script assumes wrapper generation stays one-to-one with `G*` filenames, so unusual include mappings such as `Los-other.c` require manual awareness elsewhere.
- The listed source is 30 lines long, so review effort should be scaled to a relatively small implementation surface.

## Test/Build Signals
This is a source-maintenance tool, not a runtime artifact. The strongest signal is whether regenerated `L*` files still match the wrappers used by the build.
