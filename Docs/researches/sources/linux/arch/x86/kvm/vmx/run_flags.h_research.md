# Research: sources/linux/arch/x86/kvm/vmx/run_flags.h

## Purpose
Defines the small VMX guest-run flag bitmask consumed by low-level VM entry assembly.

## Important APIs/Data Structures
- `VMX_RUN_VMRESUME`: request `VMRESUME` instead of `VMLAUNCH`.
- `VMX_RUN_SAVE_SPEC_CTRL`: request guest `SPEC_CTRL` save handling.
- `VMX_RUN_CLEAR_CPU_BUFFERS_FOR_MMIO`: request CPU-buffer clearing when the guest may touch host MMIO mappings.

## Control Flow
- There is no control flow in the header itself; the bits are interpreted in `vmenter.S` to choose the entry instruction and to apply speculation/MMIO mitigations.

## Dependencies
- Relies on `BIT()` being available from normal kernel include context before inclusion.

## Integration Points
- Included by `vmenter.S` and any C code that prepares VMX run flags before entering the guest.
- The values are ABI-like within the VMX implementation because the assembly directly decodes stack-passed bits.

## Risks
- Any bit renumbering must stay synchronized with `vmenter.S`; there is no type safety between C and assembly.
- New flags expand a very latency-sensitive path and must preserve entry-stack layout assumptions.

## Test/Build Signals
- Build failures would surface quickly if the constants drift from assembly consumers.
- Runtime validation is indirect through correct selection of `VMLAUNCH`/`VMRESUME` and mitigation behavior.
