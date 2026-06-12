# Research: sources/linux/tools/testing/selftests/bpf/bpf_legacy.h

## Purpose
Provides legacy packet-load macro names for BPF programs.

## Important APIs/data structures
Defines `load_byte(skb, off)`, `load_half(skb, off)`, and `load_word(skb, off)` as wrappers over `__builtin_bpf_load_byte/half/word`.

## Control flow
The macros expand directly at compile time and ignore the `skb` argument except for legacy call shape compatibility.

## Dependencies
Requires compiler support for BPF packet load builtins.

## Integration points
Lets older selftest programs or examples compile without rewriting direct packet access calls.

## Risks
Legacy packet load builtins are limited to supported program types and may be less flexible than modern direct packet access.

## Test/build signals
Build success for older BPF programs using these names is the primary signal.
