# Research: sources/llvm-project/lldb/scripts/install_custom_python.py

## Purpose
This script copies a custom-built Python 2.7 distribution into a canonical layout suitable for LLDB builds, especially Windows builds that need a custom interpreter distribution with expected executables, DLLs, headers, libraries, and standard modules.

## Important APIs/data structures
File-copy helpers are `copy_one_file`, `copy_named_files`, `copy_subdirectory`, and `copy_distro`. `copy_distro` is the central routine and installs one architecture-specific distribution under a destination subdirectory, with `source_prefix` selecting `PCbuild` or `PCbuild/amd64`.

## Control flow
The script parses `--source`, `--dest`, `--overwrite`, and `--silent`. It validates the source directory, handles an existing destination by requiring overwrite and optional confirmation, removes the old destination if allowed, creates the destination, then calls `copy_distro` for `x86` and `x64`.

## Dependencies
It uses standard `argparse`, `itertools`, `os`, `shutil`, and `sys`. It assumes the source tree has Windows CPython 2.7-style directories and build outputs such as `PCbuild`, `Include`, `Lib`, `Tools`, DLLs, PDBs, PYDs, and import libraries.

## Integration points
The output layout supports LLDB build/test setups that set `PYTHONHOME` or otherwise point LLDB to a custom Python distribution. It is a developer/packaging support script rather than part of normal compilation.

## Risks
The script is destructive with `--overwrite` and uses `shutil.rmtree` after a simple prompt. It assumes Python 2.7 filenames like `python27`, so it is not generic for modern Python versions. Missing optional files are not tolerated because `copyfile` will fail.

## Test/build signals
Signals include a populated destination with `x86` and `x64` subtrees and LLDB successfully configuring/running against that Python distribution. Focused testing can run against a fixture tree containing the expected files.
