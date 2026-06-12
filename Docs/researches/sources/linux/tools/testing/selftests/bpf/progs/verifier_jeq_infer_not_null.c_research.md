# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_jeq_infer_not_null.c

## Purpose
This file tests nullability inference from equality and inequality comparisons. It checks that comparisons can refine `PTR_TO_SOCKET_OR_NULL` and `PTR_TO_MAP_VALUE_OR_NULL` into non-null pointer types on the correct branch only.

## Important APIs/Data Structures
It defines an `XSKMAP` map and uses socket lookup-style pointers plus map lookup results. Naked programs compare nullable pointer registers against zero or each other and then attempt dereference.

## Control Flow
For socket pointers, paired tests exercise JNE false/true and JEQ true/false branches to verify exactly which branch proves non-null. XDP tests perform map lookup and compare nullable map value pointers, then read from the pointer only after the verifier should infer non-null.

## Dependencies
The behavior depends on verifier branch refinement for nullable pointer types, pointer comparison rules, XDP map lookup metadata, and cgroup/skb socket pointer helpers. It uses `bpf_misc.h` log and outcome annotations.

## Integration Points
The harness validates successful dereference on proven non-null paths and failure messages for dereferencing still-nullable pointers. Log-level tests assert instruction-flow details around reg-reg null checks.

## Risks
Pointer comparison restrictions differ for privileged and unprivileged loading, and some tests intentionally expect unprivileged failure. Branch inference precision and log formatting are the main fragility points.

## Test/Build Signals
Expected signals include success for correctly inferred non-null branches and verifier rejection for branches where the pointer remains `sock_or_null`. XDP map-value null checks should load when the verifier can prove non-null before dereference.
