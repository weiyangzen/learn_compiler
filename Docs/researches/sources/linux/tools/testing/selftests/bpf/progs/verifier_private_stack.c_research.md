# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_private_stack.c

## Purpose
This file tests private-stack JIT support for BPF programs on supported architectures. It verifies when a program or callback should use per-CPU private stack space versus ordinary stack, including nested call depth, exceptions, and async timer callbacks.

## Important APIs/Data Structures
The source includes `vmlinux.h`, `bpf_experimental.h`, and `bpf_misc.h`. It defines `MAX_BPF_STACK`, `struct elem` containing `struct bpf_timer`, an array map `array`, global `glob`, subprograms `subprog1/subprog2`, timer callbacks `timer_cb1/timer_cb2`, and calls to `bpf_loop`, `bpf_throw`, `bpf_map_lookup_elem`, `bpf_timer_init`, `bpf_timer_set_callback`, and `bpf_timer_start`.

## Control Flow
On x86 and arm64, early naked programs write deep stack slots and inspect expected JIT code showing private-stack frame setup or ordinary stack use. Nested and callback tests call subprograms or `bpf_loop` callbacks whose cumulative stack depth exceeds ordinary limits. Exception tests write to deep stack then call `bpf_throw` in main or subprogram paths. Async callback tests compare a timer callback that cannot nest with one that can nest through `subprog1`.

## Dependencies
Coverage depends on architecture guards for x86 and arm64, private-stack JIT implementation, JIT-disassembly matching via `__jited`, timer kfunc/helper availability, and exception support from experimental BPF headers. Unsupported architectures compile a dummy success test.

## Integration Points
The file integrates with JIT selftest matching rather than only verifier pass/fail. Fentry targets and kprobe/raw tracepoint sections exercise different program classes and stack-allocation decisions.

## Risks
JIT output matching is inherently brittle across codegen changes. Architecture guard changes can reduce coverage to the dummy path. Timer callback nesting analysis must remain consistent with private-stack allocation rules.

## Test/Build Signals
Expected signals include successful verification and matching `__jited` fragments showing private stack base setup or ordinary stack allocation. Async callback test 2 should show ordinary stack allocation where potential nesting prevents private-stack use.
