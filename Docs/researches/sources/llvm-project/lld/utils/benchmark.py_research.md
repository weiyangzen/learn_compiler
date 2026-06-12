# Research: sources/llvm-project/lld/utils/benchmark.py

## Purpose
This utility discovers linker benchmark response files, runs `perf stat` around repeated `ld.lld` links, converts measurements into LNT JSON, and submits them to an LNT server.

## Important APIs/Data Structures
- Python imports: `os`, `glob`, `re`, `subprocess`, `json`, `datetime`, `argparse`, `urllib.parse`, `urllib.request`.
- Functions/classes defined: `getBenchmarks`, `parsePerfNum`, `parsePerfLine`, `parsePerf`, `run`, `combinePerfRun`, `perf`, `runBench`, `buildLntJson`, `submitToServer`.
- Command-line arguments include `benchmark_directory`, `--runs`, `--wrapper`, `--machine`, `--revision`, `--threads`.

## Control Flow
- Parse benchmark directory, machine, revision, wrapper, run count, threads setting, and submission URL.
- Discover `*/response*.txt` cases, warm the cache, run each link repeatedly under `perf stat`, parse numeric metrics, then combine samples by metric name.
- Build an LNT v2 JSON payload and submit it as `input_data` with `urlopen`.

## Dependencies
- External tools are invoked through `subprocess`, including linker, benchmark, build, or VCS tools depending on the script.
- Depends on local benchmark/reproducer response files and the filesystem layout implied by the arguments.

## Integration Points
- Integrates with LLD performance workflows rather than linker runtime behavior.
- Outputs either submitted LNT JSON metrics or a local `results.csv` suitable for statistical comparison.

## Risks
- The parser assumes `perf stat` output contains `seconds time elapsed` and comment-delimited metric lines.
- The script deletes a file named `t` in benchmark directories; incorrect working directories or stale outputs can affect runs.

## Test/Build Signals
- No in-repo test harness is declared in the file; success is completed subprocesses and generated/submitted benchmark data.
- Failures propagate through exceptions or checked subprocess return codes for key commands.
