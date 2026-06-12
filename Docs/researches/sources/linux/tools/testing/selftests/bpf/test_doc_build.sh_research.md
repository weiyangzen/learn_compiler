# Research: sources/linux/tools/testing/selftests/bpf/test_doc_build.sh

## Purpose
This shell selftest verifies that the BPF user documentation can be built from the kernel tree. It is a small wrapper around the kernel documentation build target.

## Important APIs/Data Structures
The script computes `SCRIPT_REL_PATH`, `SCRIPT_REL_DIR`, and `KDIR_ROOT_DIR` with `realpath` and `dirname`. It then invokes `make -s` with the `SPHINXDIRS` variable set to the script-relative documentation directory.

## Control Flow
Execution derives the script's absolute path, walks up to the kernel root, recomputes the path relative to that root, and runs `make -s -C "$KDIR_ROOT_DIR" SPHINXDIRS="$SCRIPT_REL_DIR" htmldocs`. The script exits with `make`'s status.

## Dependencies
It depends on Bash, `realpath`, `dirname`, GNU make, kernel documentation build infrastructure, and Sphinx documentation dependencies installed in the environment.

## Integration Points
The script is intended to run from the BPF selftests area while building docs from the top-level kernel Makefile. It uses the selftest path as the documentation subdirectory selector.

## Risks
The path calculation assumes the script remains under `tools/testing/selftests/bpf/`. Documentation failures may reflect missing host Sphinx packages rather than broken BPF docs. `realpath --relative-to` availability is required.

## Test/Build Signals
Success is a zero exit status from `make htmldocs`. Failures are the standard kernel documentation build diagnostics.
