# Research: sources/linux/tools/arch/x86/include/uapi/asm/perf_regs.h

## Purpose
`perf_regs.h` defines the x86 register numbering ABI used by perf sample register masks.

## Important APIs/Data Structures
- `enum perf_event_x86_regs` enumerates general-purpose, segment, instruction pointer, flags, and XMM registers.
- `PERF_REG_X86_32_MAX` and `PERF_REG_X86_64_MAX` delimit GPR availability by mode.
- XMM registers start at bit positions 32, 34, ... because each 128-bit register consumes two bits.
- `PERF_REG_X86_XMM_MAX` and `PERF_REG_EXTENDED_MASK` help separate extended register bits.

## Control Flow
There is no runtime control flow. The enum values are consumed as bit indices in perf register masks.

## Dependencies
- Standalone UAPI header with include guards.
- Semantically tied to perf event sample register ABI and x86 register files.

## Integration Points
- `perf_event_open` users select sampled registers using these indices.
- Perf tools decode register masks and display captured register values according to this ordering.
- Kernel perf code must fill sample payloads in a matching order.

## Risks
- Renumbering enum values breaks perf user ABI.
- XMM registers require two mask bits; treating them as single-bit entries truncates sample requests.
- 32-bit consumers must respect `PERF_REG_X86_32_MAX`.

## Test/Build Signals
- Perf build tests should compile register-mask code against this header.
- Runtime perf tests can request GPR and XMM register samples and validate payload lengths.
- ABI tests should pin enum numeric values.
