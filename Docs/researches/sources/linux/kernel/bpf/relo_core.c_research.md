# Research: sources/linux/kernel/bpf/relo_core.c

## Purpose
This file is a kernel-side wrapper that includes the shared libbpf CO-RE relocation implementation from `tools/lib/bpf/relo_core.c`. It allows kernel BPF code to reuse the same relocation logic source rather than maintaining a separate copy.

## Important APIs/Data Structures
The file itself defines no new APIs or structures. Its effective API surface is whatever functions, data structures, and static helpers are provided by the included shared `relo_core.c` source at compile time.

## Control Flow
There is no local control flow beyond preprocessing. Compilation substitutes the referenced shared source file into this kernel translation unit.

## Dependencies
The dependency is the relative include path `../../tools/lib/bpf/relo_core.c`, plus all headers and compile-time assumptions required by that shared source in the kernel build environment.

## Integration Points
Kernel BPF CO-RE relocation paths build this translation unit to get relocation matching and calculation behavior aligned with libbpf. Any behavior change in the tools source directly affects the kernel build that includes it.

## Risks
The wrapper tightly couples kernel compilation to tools/lib/bpf source compatibility. A change that works for userspace libbpf but assumes userspace-only headers or helpers could break kernel compilation here. Local analysis must inspect the included file for substantive algorithm changes.

## Test/Build Signals
Build signals are successful compilation of this wrapper and the included shared source in the kernel context. Runtime signals come from CO-RE relocation tests and verifier/load paths that depend on kernel-side relocation behavior.
