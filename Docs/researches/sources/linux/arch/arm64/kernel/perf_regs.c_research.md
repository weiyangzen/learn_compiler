# Research: sources/linux/arch/arm64/kernel/perf_regs.c

## Purpose
Defines the arm64 perf sampled-register ABI, including odd compat-task handling and the optional extended SVE vector-granule register.

## Important APIs/Data Structures
The main functions are `perf_reg_value()`, `perf_reg_validate()`, and `perf_reg_abi()`, plus the helper `perf_ext_regs_value()`. It references the arm64 perf register numbering in `<asm/perf_regs.h>` and `struct pt_regs`.

## Control Flow
`perf_reg_value()` validates the index, then either serves a compat-task special case or returns native register values from `pt_regs`. Compat mode is intentionally ABI-preserving even for 64-bit consumers inspecting 32-bit tasks, mapping `SP_usr`, `LR_usr`, and `PC` into the places a 64-bit unwinder expects. `perf_ext_regs_value()` currently exposes only `PERF_REG_ARM64_VG`, derived from the current task’s SVE vector length.

## Dependencies
Depends on compat mode detection, SVE capability checks, task stack/register layout, and the perf event ABI definitions.

## Integration Points
Used by perf sample collection and consumers that request register dumps. It bridges generic perf bitmasks to the arm64/compat register encoding that user space has to interpret.

## Risks
The compat behavior is explicitly “weird” but ABI-frozen, so cleanup is not an option. Any change to register numbering or meaning would break existing perf tooling and unwinders.

## Test/Build Signals
Warnings fire for invalid register indices or unexpected extended-register requests. Build/runtime behavior depends on compat support and SVE availability.
