# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_spill_fill.c

## Purpose
This file is a large verifier regression suite for stack spill/fill semantics. It checks how scalar values, pointers, partial-width stores, stack slot types, precision marks, and old/current verifier states interact when values are spilled to and reloaded from the BPF stack.

## Important APIs/Data Structures
The suite uses several map-backed data sections and BPF maps to create map-value pointers and bounded memory-access scenarios. It is dominated by naked inline assembly with `SEC("socket")`, `SEC("xdp")`, and `SEC("raw_tp")`, plus annotations for success, failure, unprivileged behavior, return values, and log messages. Important concepts are stack slot classes such as scalar, spill, misc, and precise stack bytes, plus 8/16/32/64-bit spill widths.

## Control Flow
Tests spill known and unknown registers to stack slots, reload them with different widths, and then use the reloaded values in pointer arithmetic, comparisons, map-value writes, or exits. Some cases intentionally combine partial stores to create invalid or imprecise stack state. Precision tests force verifier backtracking through stack loads and stores, including subregister loads that must preserve or clear scalar IDs. Later tests compare old imprecise scalar states against current stack misc/scalar states to ensure pruning does not accept unsafe reads.

## Dependencies
The file depends on `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, and `bpf_misc.h`, plus verifier log stability. It depends on the verifier's stack model, scalar ID assignment, subregister tracking, unprivileged stack-read restrictions, and map-value bounds checks.

## Integration Points
It integrates directly with verifier stack-state logic, especially `check_stack_read/write`, spill/fill propagation, precision backtracking, and `regsafe` state comparison. XDP sections additionally exercise ctx pointer arithmetic after stack reloads.

## Risks
This file is brittle because many assertions target exact log fragments and instruction indexes. Partial-width stack writes are subtle security boundaries; accepting an unsafe old/current state comparison could permit uninitialized stack reads or pointer misuse. Changes to precision propagation or subregister ID handling should be validated against this suite carefully.

## Test/Build Signals
Success signals include expected return values, `safe` pruning messages, and processed-instruction counts. Failure signals include invalid stack read messages, map bounds errors, and pointer arithmetic rejections such as math between a context pointer and an invalid scalar. Privileged and unprivileged expectations intentionally diverge for some stack-read cases.
