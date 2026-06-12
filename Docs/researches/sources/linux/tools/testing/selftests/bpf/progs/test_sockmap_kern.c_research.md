# Research: sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_kern.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_sockmap_kern.c` is a BPF selftest source whose purpose is to exercise sockmap, sockhash, socket lookup, or socket storage BPF program behavior. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include key macros/constants `SOCKMAP`, `TEST_MAP_TYPE`.

## Control Flow

The file is mostly declarative; control flow is supplied by the including or loading harness, which uses these declarations to exercise BPF object loading behavior.

## Dependencies

It depends on local selftest headers `./test_sockmap_kern.h`.

## Integration Points

## Integration points
local include files connect this object to shared selftest fixtures.

## Risks

Socket map state, redirect return codes, and hook type compatibility are sensitive to harness setup. Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness.
