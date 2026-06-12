# Research: sources/linux/tools/arch/arm64/include/uapi/asm/perf_regs.h

## Purpose
- Defines the arm64 perf sampled-register UAPI numbers consumed by perf tooling and BPF/perf register masks.

## Important APIs/Data Structures
- `PERF_REG_ARM64_X0` through `X30`, `SP`, `PC`, `PSTATE`, and `MAX` enumerate perf sample register IDs.
- `PERF_REG_ARM64_VG` extends the ABI with vector granule reporting.
- `PERF_REG_EXTENDED_MASK` identifies the optional extended VG bit.

## Control Flow
- No runtime control flow exists; the enum order is the ABI used to interpret bit positions in perf register masks.
- Consumers set or test `1ULL << enum_value` to request or decode sampled registers.

## Dependencies
- Depends only on the C preprocessor and compiler enum handling.
- Included from perf UAPI and tools code that builds architecture-specific register masks.

## Integration Points
- Integrated with `PERF_SAMPLE_REGS_USER` and related perf_event register mask handling.
- Perf unwinding, scripting, and sample dump code use these enum values to label register payloads.

## Risks
- Because this mirrors architecture ABI or kernel-side definitions for tools, local edits can silently desynchronize perf, KVM, or utility builds from the kernel contract.
- Changing enum order or reusing values would break the perf ABI for saved samples.
- Consumers must honor `MAX` and any architecture-specific mask constants to avoid requesting unsupported registers.

## Test/Build Signals
- Build signal is successful preprocessing or compilation of a tool that includes this header; there is no standalone unit test in the file itself.
- Runtime signal is perf successfully collecting and printing requested register samples on this architecture.
