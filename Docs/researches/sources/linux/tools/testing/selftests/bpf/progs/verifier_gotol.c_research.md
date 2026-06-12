# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_gotol.c

## Purpose
This file tests long unconditional jumps (`gotol`) for CPU v4-capable BPF instruction generation. It verifies both small and large immediate jump offsets, with a fallback dummy program when the compiler or JIT lacks support.

## Important APIs/Data Structures
The programs are naked socket programs using inline assembly jump labels and long jump encoding. The file relies on conditional compilation around CPU v4 instruction availability.

## Control Flow
The small immediate test jumps over code and returns one. The large immediate test uses a much larger encoded jump path and returns 40000. If unsupported, a dummy test loads successfully without exercising long jumps.

## Dependencies
Dependencies are BPF UAPI headers, libbpf helpers, `bpf_misc.h`, compiler support for the relevant instruction form, and kernel/JIT support for CPU v4 jump encodings.

## Integration Points
The harness checks expected returns and notes unprivileged behavior for the large immediate path. The fallback program prevents build failure on unsupported compiler or JIT combinations.

## Risks
Instruction encoding support varies by toolchain and architecture. Large-offset jump verifier/JIT bugs may appear only when CPU v4 support is active.

## Test/Build Signals
On supported systems, the small and large jump programs should load and return one and 40000 respectively. On unsupported systems, only the dummy success path is meaningful.
