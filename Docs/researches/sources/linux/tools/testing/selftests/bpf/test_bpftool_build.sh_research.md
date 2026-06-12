# Research: sources/linux/tools/testing/selftests/bpf/test_bpftool_build.sh

## Purpose
This shell selftest verifies that `bpftool` can be built from several supported entry points and output-directory configurations.

## Important APIs/Data Structures
Important shell functions are `return_value`, `check`, `make_and_clean`, and `make_with_tmpdir`. State variables include `J` for forwarded make flags, `ERROR` for accumulated failures, and `TMPDIR` for temporary output directories.

## Control Flow
The script handles `-h/--help`, computes the kernel repository root relative to the script path, skips with KSFT code 4 when bpftool sources are missing, then tries builds through top-level kbuild, from `tools/bpf/bpftool`, from `tools/`, and from the bpftool directory itself. Each build checks for an executable `bpftool`, cleans the build output, records failures without stopping immediately, and removes temporary directories on exit.

## Dependencies
It depends on bash, GNU `realpath`, `dirname`, `mktemp`, `find`, `make`, kernel source layout, and `tools/bpf/bpftool/Makefile`.

## Integration Points
The script is run by kselftest or manually from the BPF selftest directory. It integrates with kernel build systems and observes supported `O=` and `OUTPUT=` behaviors.

## Risks
It mutates build directories through `make clean` and creates/removes temporary directories. Some output-directory combinations are intentionally skipped as unsupported. Results depend on host build dependencies for bpftool.

## Test/Build Signals
Expected output lists attempted build modes, skips unsupported modes, prints found `bpftool` binaries, and exits zero only if all attempted builds succeeded and produced an executable.
