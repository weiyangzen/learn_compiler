# Research: sources/llvm-project/llvm-libgcc/generate_version_script.py

## Purpose
Generates a draft version script by intersecting exported function symbols from LLVM runtimes with symbols from an existing `libgcc_s.so.1`.

## Important APIs/Data Structures
`split_suffix`, `invert_mapping`, `intersection`, `find_function_names`, `to_file`, `read_args`, and `main`. CLI options are `--compiler_rt`, `--libunwind`, and `--libgcc_s`.

## Control Flow
The script reads defined function symbols from compiler-rt, libunwind, and libgcc_s using `llvm-readelf -su`. It parses GCC symbol version suffixes, keeps the lowest-priority version for symbols also present in LLVM runtimes, groups symbols by version, and writes `new-gcc_s-symbols` next to the script.

## Dependencies
Uses Python `argparse`, `subprocess`, `sys`, `os`, `collections.defaultdict`, `itertools.chain`, and the external `llvm-readelf` executable.

## Integration Points
Supports manual maintenance of `gcc_s.ver.in` used by llvm-libgcc's CMake build. The output explicitly warns not to check it in directly; maintainers should integrate relevant entries into the version script source.

## Risks
Parsing assumes `llvm-readelf` column layout and GCC-style symbol suffixes. It exits the whole process on readelf failure. The version priority heuristic treats default `@@` symbols specially and may require human review.

## Test/Build Signals
Run it with existing runtime archives and a platform libgcc_s. A successful run creates `new-gcc_s-symbols`; correctness is reviewed by comparing generated version blocks against expected ABI compatibility requirements.
