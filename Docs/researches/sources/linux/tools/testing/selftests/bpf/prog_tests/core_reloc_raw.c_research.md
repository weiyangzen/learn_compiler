# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/core_reloc_raw.c

## Purpose
Tests raw CO-RE relocation handling at the instruction/relocation level rather than through the larger typed case table.

## Important APIs/data structures
Uses libbpf object loading options, BTF inputs, generated raw-relocation BPF objects, and test cases that encode expected relocation outcomes.

## Control flow
The file opens selected BPF objects with specified BTF context, loads them, and checks either successful relocation results or expected failures. It focuses on raw relocation paths and verifier/load feedback.

## Dependencies
Requires generated raw relocation objects, matching BTF fixtures, and libbpf CO-RE support.

## Integration points
Complements `core_reloc.c` by covering lower-level relocation forms.

## Risks
Relocation errors can surface as generic load failures unless verifier/libbpf logs are inspected.

## Test/build signals
Passing signal is expected load status and matching relocated data for raw relocation cases.
