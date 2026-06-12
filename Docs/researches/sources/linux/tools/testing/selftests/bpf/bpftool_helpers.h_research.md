# Research: sources/linux/tools/testing/selftests/bpf/bpftool_helpers.h

## Purpose
Declares the bpftool invocation helper API for BPF selftests.

## Important APIs/data structures
Defines `MAX_BPFTOOL_CMD_LEN` and declares `run_bpftool_command()` and `get_bpftool_command_output()`.

## Control flow
Header only; callers include it and link with `bpftool_helpers.c`.

## Dependencies
Includes standard library, stdio, and bool headers.

## Integration points
Shared interface between tests and the implementation file.

## Risks
The maximum command length constant is smaller than the implementation's full command buffer and should not be assumed to cover all internal command construction.

## Test/build signals
Compile/link success requires this header and `bpftool_helpers.c` to agree on prototypes.
