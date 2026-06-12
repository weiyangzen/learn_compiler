# Research: sources/linux/arch/x86/include/uapi/asm/perf_regs.h

## Purpose
Defines the x86 register enumeration used by perf sample register capture.

## Important APIs/Data Structures
The core item is `enum perf_event_x86_regs`, along with `PERF_REG_EXTENDED_MASK` to describe the extended register region.

## Control Flow
No logic lives here. Perf and userspace tooling use the enum numbering to encode which CPU registers are present in sampled register masks and payloads.

## Dependencies
Standalone UAPI enum header.

## Integration Points
Aligns perf kernel sampling with userspace decoders for x86 architectural registers, including vector state boundaries indicated by the mask.

## Risks
Enum renumbering would break perf ABI decoding. The extended-mask boundary is also important for forward-compatible userspace register parsing.

## Test/Build Signals
Build signal is inclusion by perf tooling. Runtime signal is accurate register dumps in perf samples.
