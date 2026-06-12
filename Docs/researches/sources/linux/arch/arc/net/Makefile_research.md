# Research: sources/linux/arch/arc/net/Makefile

## Purpose
Controls whether the ARC eBPF JIT backend is built.

## Important APIs/Data Structures
- Uses `obj-$(CONFIG_BPF_JIT)` inside an `ifeq ($(CONFIG_ISA_ARCV2),y)` guard.

## Control Flow
- Builds `bpf_jit_core.o` and `bpf_jit_arcv2.o` only when both ARCv2 and `CONFIG_BPF_JIT` are enabled.
- Produces no ARC net objects on ARCompact builds.

## Dependencies
- Depends on the generic BPF JIT core object plus ARCv2 backend source.

## Integration Points
- This file is the build gate between generic eBPF JIT support and the ARC architecture backend.

## Risks
- Limited but important: enabling the backend on unsupported ISA generations would be incorrect, hence the explicit ARCv2 guard.

## Test/Build Signals
- Build signal is presence or absence of JIT objects based on ARCv2/BPF_JIT config.
- Runtime signal is whether ARC can JIT eBPF programs rather than falling back to the interpreter.
