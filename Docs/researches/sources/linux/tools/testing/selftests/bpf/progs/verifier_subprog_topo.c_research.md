# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_subprog_topo.c

## Purpose
This file verifies topological ordering of BPF subprogram verification. It covers linear call chains, diamond-shaped call graphs, mixed static/global functions, shared leaves, duplicate calls, callbacks passed to `bpf_loop`, and programs with no calls.

## Important APIs/Data Structures
The file defines multiple static naked subprograms (`linear_b`, `linear_a`, `diamond_*`, `static_leaf`, `shared_leaf`, `dup_leaf`, `loop_cb2_leaf`) plus global C functions (`global_a`, `global_b`) and callback functions (`loop_cb`, `loop_cb2`). It uses `SEC("?raw_tp")`, `__success`, `__log_level(2)`, and expected `topo_order[...] = ...` messages.

## Control Flow
Each exported test program calls a particular subprogram graph. Linear tests call `linear_a`, which calls `linear_b`. Diamond tests call two branches sharing `diamond_c`. Mixed and shared tests combine static leaves with global functions. Duplicate-call tests call the same leaf more than once. Callback tests pass callback functions to `bpf_loop`, including a callback that calls another leaf. The no-call test exits directly.

## Dependencies
The file depends on `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, and `bpf_misc.h`. It depends on verifier diagnostic output for topological subprogram order and on helper support for `bpf_loop`.

## Integration Points
It integrates with the verifier's subprogram dependency graph builder and ordering logic. It also touches global function BTF-aware handling and callback subprogram discovery from helper arguments.

## Risks
The tests intentionally assert log order rather than runtime output, so they are sensitive to ordering algorithm changes even when program semantics are unchanged. Duplicate or shared callees are important edge cases because an incorrect topo sort could verify callers before callees or emit redundant ordering.

## Test/Build Signals
All programs are expected to load successfully and emit the specified `topo_order` log lines. The strongest signal is that leaves appear before their callers and callbacks appear before programs that pass them to `bpf_loop`.
