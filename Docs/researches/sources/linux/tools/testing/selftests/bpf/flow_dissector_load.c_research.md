# Research: sources/linux/tools/testing/selftests/bpf/flow_dissector_load.c

## Purpose
Command-line utility for attaching or detaching a BPF flow dissector program and pinning/unpinning its object.

## Important APIs/data structures
Global config includes pin path `/sys/fs/bpf/flow_dissector`, program-array map name `jmp_table`, attach flag, program section name, and object path.

## Control flow
Option parsing accepts `-a`, `-d`, `-p path`, and `-s section`, enforcing attach/detach exclusivity and required attach inputs. Attach mode loads with `bpf_flow_load()`, attaches with `bpf_prog_attach(..., BPF_FLOW_DISSECTOR)`, and pins the object. Detach mode calls `bpf_prog_detach()` and removes the pin directory.

## Dependencies
Uses libbpf, `bpf/bpf.h`, getopt, filesystem utilities, and `flow_dissector_load.h`.

## Integration points
Supports flow dissector selftests that need a standalone attach/detach helper.

## Risks
Detach uses `system("rm -r ...")` with a fixed path. Attach requires privileges and a compatible flow dissector program.

## Test/build signals
Successful attach pins the object at the configured path; successful detach removes it without errors.
