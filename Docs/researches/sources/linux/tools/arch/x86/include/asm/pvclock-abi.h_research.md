# Research: sources/linux/tools/arch/x86/include/asm/pvclock-abi.h

## Purpose
`pvclock-abi.h` defines the stable paravirtual clock structures shared between hypervisors and x86 guests, notably Xen and KVM.

## Important APIs/Data Structures
- `struct pvclock_vcpu_time_info` holds versioning, TSC timestamp, system time, multiplier, shift, and flags for one vCPU.
- `struct pvclock_wall_clock` holds a versioned wall-clock base time.
- `PVCLOCK_TSC_STABLE_BIT`, `PVCLOCK_GUEST_STOPPED`, and legacy `PVCLOCK_COUNTS_FROM_ZERO` define flag bits.

## Control Flow
There is no control flow in this ABI header. The comments define the version protocol: writers make the version odd while updating and even when complete; readers compare before and after reading fields.

## Dependencies
- Intended for C consumers only under `#ifndef __ASSEMBLER__`.
- Uses Linux fixed-width integer typedefs expected from surrounding include context.
- Packed attributes fix layout for hypervisor/guest communication.

## Integration Points
- `pvclock.h` builds read helpers on top of these ABI structs.
- KVM and Xen guests map or receive these structures from hypervisor-provided memory.
- User and tool code that inspects pvclock data depends on the exact struct layout.

## Risks
- The comment explicitly says the structs must not be changed; layout changes break guest/hypervisor ABI.
- Readers must respect the version protocol or can observe torn time data.
- `PVCLOCK_COUNTS_FROM_ZERO` is retained for compatibility but should not be used for new behavior.

## Test/Build Signals
- Build signal is successful inclusion by pvclock consumers.
- ABI tests should assert struct sizes and offsets.
- Runtime clocksource tests should stress concurrent hypervisor updates and reader retry handling.
