# Research: sources/llvm-project/lld/utils/run_benchmark.py

## Purpose
This utility compares lld performance between two commits by building randomized binary variants and timing an existing reproducer with hyperfine.

## Important APIs/Data Structures
- Python imports: `argparse`, `os`, `shutil`, `subprocess`, `tempfile`.
- Functions/classes defined: `extract_link_command`, `generate_binary_variants`, `hyperfine_link_command`.
- Command-line arguments include `--base-commit`, `--test-commit`, `--test-case`, `--num-iterations`, `--num-binary-variants`, `--output-dir`, `--ldflags`.

## Control Flow
- Parse base/test commits, reproducer response file, iteration count, binary variant count, output directory, and optional lld flags.
- Require a clean git tree, resolve commits, copy the test case into a temporary directory, checkout each commit, build `lld`, and generate randomized-section-padding binaries.
- Run hyperfine with an iteration parameter that alternates binary variants, export CSV results, then remove the temporary directory.

## Dependencies
- External tools are invoked through `subprocess`, including linker, benchmark, build, or VCS tools depending on the script.
- Depends on local benchmark/reproducer response files and the filesystem layout implied by the arguments.

## Integration Points
- Integrates with LLD performance workflows rather than linker runtime behavior.
- Outputs either submitted LNT JSON metrics or a local `results.csv` suitable for statistical comparison.

## Risks
- The script performs `git checkout` and requires a clean tree, so it is intentionally disruptive if run in a working checkout.
- It assumes Ninja, hyperfine, tmpfs-backed `/tmp`, and lld support for `--randomize-section-padding`.

## Test/Build Signals
- No in-repo test harness is declared in the file; success is completed subprocesses and generated/submitted benchmark data.
- Failures propagate through exceptions or checked subprocess return codes for key commands.
