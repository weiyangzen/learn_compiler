# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/link_pinning.c

## Purpose
Tests pinning, reopening, path inspection, and unpinning of BPF links for raw tracepoint and tp_btf-style attachments.

## Important APIs/Data Structures
Uses `test_link_pinning.skel.h`, `struct bpf_link`, `bpf_program__attach`, `bpf_link__pin`, `bpf_link__pin_path`, `bpf_link__open`, `bpf_link__unpin`, and filesystem stat/open helpers for pin paths.

## Control Flow
`test_link_pinning()` runs subtests for the selected program attachment type. Each helper attaches a program, pins the link to bpffs, verifies the pin path, destroys/reopens the link from the pin, unpins it, and cleans up link objects.

## Dependencies
Depends on bpffs availability, generated attachable programs, and kernel support for link pinning for the tested link types.

## Integration Points
Validates libbpf link lifecycle APIs and persistent link objects as used by long-lived BPF deployments.

## Risks
Pin path cleanup is important for repeatability. Environment without mounted bpffs or required attach support will fail before semantic link-pinning checks.

## Test/Build Signals
Subtests are `pin_raw_tp` and `pin_tp_btf`. Passing requires attach success, pin success, expected pin path reporting, successful reopen by path, unpin success, and clean link destruction.
