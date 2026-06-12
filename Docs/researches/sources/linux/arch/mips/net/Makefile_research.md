# Research: sources/linux/arch/mips/net/Makefile

## Purpose
Selects the MIPS eBPF JIT objects to build, splitting common logic from 32-bit and 64-bit backend implementations.

## Important APIs/data structures
- `obj-$(CONFIG_BPF_JIT) += bpf_jit_comp.o` always builds the shared JIT core when BPF JIT is enabled.
- The `ifeq ($(CONFIG_32BIT),y)` branch chooses `bpf_jit_comp32.o`; the `else` branch chooses `bpf_jit_comp64.o`.

## Control flow
Build behavior is gated first on `CONFIG_BPF_JIT`, then on `CONFIG_32BIT`. Every enabled build gets the common file, plus exactly one architecture-width-specific backend.

## Dependencies
Depends on kernel config symbols `CONFIG_BPF_JIT` and `CONFIG_32BIT`.

## Integration points
This makefile expresses the structural split described in `bpf_jit_comp.c`: shared control logic in one file and ABI/register-width-specific emission code in width-specific backends.

## Risks
The split requires the common file and chosen backend to stay in lockstep. A missing object or bad width branch would surface as unresolved symbols or incorrect JIT behavior.

## Test/build signals
The config-gated object list is the primary build signal. Validation comes from successful MIPS builds with BPF JIT enabled on both 32-bit and 64-bit configurations.
